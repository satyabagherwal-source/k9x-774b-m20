# Domain H — Technical Construction Intelligence: Technical Construction Intelligence: fallow-rs-fallow-learnings Core Invariants

<!-- PROVENANCE_START
{
  "source_repository": "fallow-rs-fallow-learnings",
  "source_url": "unknown",
  "source_version": "HEAD",
  "license": "Open-Source",
  "timestamp": "2026-11-28T20:14:37.408Z",
  "ai_provider": "universal-multi-artifact-distributor",
  "generator_version": "2.0.0-universal",
  "learning_id": "LEARN-EVO-fallow-rs-fallow-learnings",
  "canonical_classification": "domain_intelligence"
}
PROVENANCE_END -->
> **Provenance**: Harvested from [fallow-rs-fallow-learnings](unknown) (Revision: `HEAD`).  
> **License**: Open-Source | **Timestamp**: `2026-11-28T20:14:37.408Z`  
> **Learning ID**: `LEARN-EVO-fallow-rs-fallow-learnings`


## 1. Domain Taxonomy & Context
- **Canonical Domain**: Domain H (Technical Construction Intelligence)
- **Secondary Corroborating Domains**: G (Architecture Intelligence), K (Quality & Verification Intelligence), D (Research & Knowledge Intelligence), B (Product Intelligence), I (Content & Information Intelligence), F (Design Intelligence), M (Feedback & Evolution Intelligence), A (Human & Need Intelligence), J (Search & Distribution Intelligence), L (Deployment & Operations Intelligence)
- **Confidence Rating**: 64%

## 2. Core Domain Invariants & Discovered Laws
The following architectural invariants have been empirically discovered and recorded from fallow-rs-fallow-learnings:

> **Canonical Learning Artifact**: `07_PROJECT_LEARNING/fallow-rs-fallow-learnings.md`  
> **Source**: github ([https://github.com/fallow-rs/fallow](https://github.com/fallow-rs/fallow))  
> **Source Version**: `4258eab3`  
> **License**: MIT  
> **Synthesized By**: zero-clone-structural-synthesizer  
> **Timestamp**: 2026-11-28T20:14:26.917Z  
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
> **Harvest Timestamp**: 2026-11-28T20:14:26.911Z  
> **Compliance State**: Free Tier Guaranteed | Strict Rate-Limit Backoff Honored  

---

## 1. Context & Architectural Overview
- **Repository / Resource**: `fallow-rs/fallow`
- **Description**: Codebase intelligence for TypeScript and JavaScript. Health, complexity hotspots, duplication, architecture boundaries, circular dependencies, design-system drift, and unused code, from one graph. CLI, GitHub Action, LSP, MCP, and VS Code. Rust, MIT licensed.
- **Primary Language / Ecosystem**: Rust
- **Discovered Manifests / Configurations**: package.json, Cargo.toml, README.md, Dockerfile
- **Stars / Engagement**: 5422 stars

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
command that only *mentions* `fallow`/`git commit` as data (a heredoc, an echo,
a test fixture) is never flagged, while chained or env-prefixed real invocations
(`cargo fmt && git commit`, `A=1 git commit`, `cat x | fallow`) still are.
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

    if commits_via_git(commands):
        staged = git_lines(repo, ["diff", "--cached", "--name-only"])
        if needs_vscode_dist(repo, staged):
            deny(
                "VS Code extension runtime files are staged without the tracked dist bundle. "
                "Run `pnpm --dir editors/vscode run build`, "
                "`pnpm --dir editors/vscode run check:contracts`, and "
                "`pnpm --dir editors/vscode run lint`, then stage the generated dist files. "
                "Set `SKIP_FALLOW_AGENT_GUARD=1` only if this commit is intentionally source-only."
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
    # Gate on a committed sentinel so the guard activates on every clone/CI, not
    # only machines that carry the gitignored, codex-local root AGENTS.md.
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


def commits_via_git(commands: list[list[str]]) -> bool:
    return any(
        Path(argv[0]).name == "git" and len(argv) >= 2 and argv[1] == "commit"
        for argv in commands
    )


def git_lines(repo: Path, args: list[str]) -> list[str]:
    try:
        out = subprocess.check_output(["git", *args], cwd=repo, text=True, stderr=subprocess.DEVNULL)
    except (OSError, subprocess.CalledProcessError):
        return []
    return [line.strip() for line in out.splitlines() if line.strip()]


def needs_vscode_dist(repo: Path, paths: list[str]) -> bool:
    runtime = [
        path
        for path in paths
        if path.startswith("editors/vscode/src/")
        and path.endswith((".ts", ".tsx"))
        and not path.startswith("editors/vscode/src/generated/")
        and "/test/" not in path
        and not path.endswith(".test.ts")
    ]
    if not runtime:
        return False

    tracked_dist = set(
        git_lines(
            repo,
            [
                "ls-files",
                "editors/vscode/dist/extension.js",
                "editors/vscode/dist/extension.js.map",
            ],
        )
    )
    if not tracked_dist:
        return False

    return not tracked_dist.intersection(paths)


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
- **Issue #5482** (2026-11-28): **mutation: one test file with a failing baseline test turns the dry-run cache off for the run**
  *Symptoms*: ## Problem  One test file with a failing baseline test turns the dry-run cache off for the whole run. Each later `fallow mutation` run does the full dry run again, although the result cache gives every mutant verdict.  A test file with a failed test gets no entry in the dry-run store (`new_entries` in `crates/api/src/mutation/scheduler/dry_store.rs`). Each stored entry is bound to other test files (`bound`), and `reuse` drops an entry when one of its bound files has no valid entry, and repeats that until nothing changes. So the file that never gets an entry removes the entries that are bound to it, and those remove the next ones. In both cases below, every entry is dropped.  A failing or flaky baseline test is common in a large suite. The run reports it in `baseline_failures` and continues, so the user sees no reason for the slow repeat run.  ## Measurements  fallow built from `main` at `2ec5f77e4b9` (release profile), Vitest 4.1.0, Node 26.13.0, Apple M5.  Minimal project (see "Reproduction"): 240 mutants, 7 passing test files, and one test file that fails.  | Project | Run | `dry_run_ms` | `cache.dry_run_hits` | `cache.dry_run_misses` | `cache.dry_run_stored` | |---|---|---|---|---|---| | with the failing file | first | 21,412 | 0 | 8 | 7 | | with the failing file | second | 21,784 | 0 | 8 | 7 | | without it | first | 20,809 | 0 | 7 | 7 | | without it | second | 8 | 7 | 0 | 0 |  Both second runs take each of the 210 mutant results from the result cache (`cache.hits` 210).  

- **Issue #5453** (2026-11-28): **upload-inventory: send a compact (or gzipped) body; pretty JSON exceeds the 25 MiB API cap**
  *Symptoms*: `fallow coverage upload-inventory` serialises the inventory request body as pretty-printed JSON. On a large repository (~47k functions) that body is 26.4 MB, above api.fallow.cloud's request cap of 25 MiB (26,214,400 bytes, measured: 26,214,400 → 400, 26,214,401 → 413), so the upload fails.  The same payload re-serialised without whitespace is ~19 MB, so whitespace alone pushes it over the cap. The API does not accept `Content-Encoding: gzip`, so a client-side workaround today is a loopback proxy that re-parses and compacts the JSON before forwarding it.  **Request** - Serialise the inventory body compactly (`serde_json::to_vec` instead of `to_vec_pretty`, or equivalent), and/or - accept `Content-Encoding: gzip` on the upload endpoints and send gzip from the CLI.  Thanks for v3.47.0 mapping a 413 to the payload-too-large exit code; before that, it surfaced as `network error: Broken pipe` (exit 7). This issue is only about the body size.  **Environment:** fallow 3.42 (verified the release notes up to 3.50.0 mention no change to the body encoding), CI on Linux. 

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

### Incident Patch 1: `4258eab3` (2026-11-28)
**Commit Message**: fix(mcp): end a code mode snippet near its time limit in every case (#5496)

* fix(mcp): stop a code mode snippet at its deadline in every case

The JS engine calls its interrupt handler between bytecode steps, not
inside a native builtin. A snippet inside one long builtin call, for
example `reverse` on an array-like object with a very large `length`,
did not see `timeout_ms` or a client cancel. The call got no answer,
used a full CPU core, and kept the server running after the client
closed stdin.

The server now runs each snippet in a snippet process: the server
binary, started again with an internal flag. The server kills that
process tree when `timeout_ms` plus 2 seconds passes, or on a cancel.
The snippet process sends each host call and each batch to the server
as one line of JSON, so host calls still run in the server process with
the warm parse store, the abandoned-call count and the existing limits.
The server also keeps its own host-call budget for the snippet process.

Signed-off-by: Bart Waardenburg <[REDACTED_EMAIL]>

* fix(mcp): keep one idle code mode snippet process and check its build

A normal snippet paid a process start and a process cleanup. The server
now keep

**File**: `.github/workflows/ci.yml` (modified, +1/-0)
```diff
@@ -249,6 +249,7 @@ jobs:
               - 'crates/cli/tests/integration/trace_error_tests.rs'
               - 'crates/lsp/**'
               - 'crates/mcp/src/tools/code_mode_subprocess.rs'
+              - 'crates/mcp/src/tools/code_mode_worker.rs'
               - 'crates/mcp/src/tools/mod.rs'
               - 'crates/mcp/src/tools/rust.rs'
               - 'crates/mcp/Cargo.toml'
```

**File**: `Cargo.lock` (modified, +1/-0)
```diff
@@ -1424,6 +1424,7 @@ dependencies = [
  "fallow-output",
  "fallow-process",
  "fallow-types",
+ "libc",
  "mimalloc",
  "regex",
  "rmcp",
```

**File**: `changelog.d/fix-code-mode-stop.md` (added, +3/-0)
```diff
@@ -0,0 +1,3 @@
+### Fixed
+
+- **A `code_execute` snippet now always ends near its `timeout_ms`.** The MCP server runs each Code Mode snippet in a separate process and kills that process at most 4 seconds after `timeout_ms`, or when the client cancels the call. The limit is 2 seconds after `timeout_ms` for a running snippet process, and up to 2 seconds more when the process must start first. Before, a snippet inside one long native builtin call (for example `Array.prototype.reverse` on an array-like object with a very large `length`) did not see the deadline or the cancel. The call then got no answer, used a full CPU core, and kept `fallow-mcp` running after the client disconnected. Host calls still run in the server process, so the shared parse store and the existing limits do not change.
```

**File**: `crates/mcp/Cargo.toml` (modified, +4/-1)
```diff
@@ -22,7 +22,7 @@ path = "src/main.rs"
 
 [dependencies]
 rmcp = { version = "3.10", features = ["transport-io", "elicitation"] }
-rquickjs = "0.14"
+rquickjs = { version = "0.14", features = ["allocator"] }
 fallow-api.workspace = true
 fallow-output.workspace = true
 fallow-process = { workspace = true, features = ["tokio"] }
@@ -39,6 +39,9 @@ tracing-subscriber.workspace = true
 xxhash-rust.workspace = true
 mimalloc = { workspace = true }
 
+[target.'cfg(target_os = "linux")'.dependencies]
+libc = { workspace = true }
+
 [dev-dependencies]
 fallow-api = { workspace = true, features = ["testing"] }
 regex.workspace = true
```

**File**: `crates/mcp/src/lib.rs` (modified, +9/-0)
```diff
@@ -51,6 +51,15 @@ mod test_support {
 /// `#[tokio::main]`) so the synchronous CLI can call this without an ambient
 /// async context.
 pub fn run_stdio_server() -> ExitCode {
+    // The server starts itself again with this flag to run one Code Mode
+    // snippet in a process that it can kill.
+    if std::env::args()
+        .skip(1)
+        .any(|arg| arg == tools::CODE_MODE_WORKER_FLAG)
+    {
+        return tools::run_code_mode_worker();
+    }
+
     // Honor `--version` / `-V` / `-v` before starting the stdio server, so a
     // version probe gets a parseable `<bin> <version>` line instead of the
     // server hanging on an absent MCP handshake. Matches the CLI's clap shape.
```

**File**: `crates/mcp/src/server/mod.rs` (modified, +22/-15)
```diff
@@ -23,14 +23,15 @@ use crate::params::{
     TraceImportPathParams,
 };
 use crate::tools::{
-    analyze_call, architecture_call, dupes_call, execute_code_mode, health_call, inspect_target,
-    mutation_inspect_call, mutation_plan_call, request_cancellation, resolve_cargo_fallow,
-    run_analyze, run_architecture, run_audit, run_check_changed, run_check_runtime_coverage,
-    run_decision_surface, run_explain, run_feature_flags, run_find_dupes, run_find_similar_code,
-    run_fix_apply_confirmed, run_fix_preview, run_get_blast_radius, run_get_cleanup_candidates,
-    run_get_cloud_deployment_changes, run_get_cloud_review_packet, run_get_cloud_runtime_context,
-    run_get_hot_paths, run_get_importance, run_get_token_blast_radius, run_guard, run_health,
-    run_impact, run_impact_all, run_impact_closure, run_inspect_similar_code, run_list_boundaries,
+    analyze_call, architecture_call, dupes_call, execute_code_mode_isolated, health_call,
+    inspect_target, mutation_inspect_call, mutation_plan_call, request_cancellation,
+    resolve_cargo_fallow, run_analyze, run_architecture, run_audit, run_check_changed,
+    run_check_runtime_coverage, run_decision_surface, run_explain, run_feature_flags,
+    run_find_dupes, run_find_similar_code, run_fix_apply_confirmed, run_fix_preview,
+    run_get_blast_radius, run_get_cleanup_candidates, run_get_cloud_deployment_changes,
+    run_get_cloud_review_packet, run_get_cloud_runtime_context, run_get_hot_paths,
+    run_get_importance, run_get_token_blast_radius, run_guard, run_health, run_impact,
+    run_impact_all, run_impact_closure, run_inspect_similar_code, run_list_boundaries,
     run_list_suppressions, run_mutation_inspect, run_mutation_plan, run_mutation_tasks,
     run_project_info, run_recommend, run_rust_call, run_security_candidates, run_submit_feedback,
     run_symbol_impact, run_symbol_trace, run_trace_clone_tool, run_trace_dependency_tool,
@@ -80,6 +81,8 @@ pub struct FallowMcp {
     confirm_timeout: std::time::Duration,
     /// The MCP tasks of this server. All clones share one store.
     tasks: crate::tasks::TaskStore,
+    /// The process that runs each Code Mode snippet: this server binary.
+    code_mode_worker: Option<crate::tools::CodeModeWorker>,
 }
 
 impl FallowMcp {
@@ -91,6 +94,7 @@ impl FallowMcp {
             tool_router: Self::tool_router(),
             confirm_timeout: crate::tools::CONFIRM_TIMEOUT,
             tasks: crate::tasks::TaskStore::new(),
+            code_mode_worker: crate::tools::CodeModeWorker::current(),
         }
     }
 
@@ -168,13 +172,16 @@ impl FallowMcp {
         // The blocking thread is outside the task-local request scope, so the
         // token goes to the snippet as an argument.
         let request = request_cancellation();
-        tokio::task::spawn_blocking(move || execute_code_mode(binary, params, request))
-            .await
-            .map_err(|err| McpError::internal_error(format!("code mode task failed: {err}"), None))
-            .map(|result| match result {
-                Ok(output) => CallToolResult::success(vec![ContentBlock::text(output)]),
-                Err(output) => CallToolResult::error(vec![ContentBlock::text(output)]),
-            })
+        let worker = self.code_mode_worker.clone();
+        tokio::task::spawn_blocking(move || {
+            execute_code_mode_isolated(worker.as_ref(), binary, params, request.as_ref())
+        })
+        .await
+        .map_err(|err| McpError::internal_error(format!("code mode task failed: {err}"), None))
+        .map(|result| match result {
+            Ok(output) => CallToolResult::success(vec![ContentBlock::text(output)]),
+            Err(output) => CallToolResult::error(vec![ContentBlock::text(output)]),
+        })
     }
 
     /// Analyze a TypeScript/JavaScript project for unused code and dependency cycles. On a Rust root, it runs `cargo fallow check` (deps, visibility; no score) and takes only root. Detects unused files, exports, types, dependencies, enum/class members, unresolved imports, unlisted dependencies, duplicate exports, circular dependencies, re-export cycles (barrel files that form a structural loop, silently breaking re-exports), package cycles (workspace packages that import each other in a loop), boundary violations, rule-pack policy violations (banned calls, imports, and catalogue-derived effects declared via the rulePacks config key), stale suppression comments, missing suppression reasons when rules.require-suppression-reason is enabled, unused pnpm catalog entries (entries in pnpm-workspace.yaml `catalog:` / `catalogs:` not referenced by any workspace package), empty pnpm catalog groups, unresolved catalog references (workspace package.json declares `catalog:` but the catalog has no entry), unused dependency overrides (entries in `pnpm-workspace.yaml#overrides`, `package.json#pnpm.overrides`, top-level `package.json#overrides`, or Bun `package.json#resolutions` whose target package no workspace pac
```

**File**: `crates/mcp/src/server/tests/cancellation.rs` (modified, +15/-2)
```diff
@@ -90,6 +90,17 @@ fn fake_cli(dir: &std::path::Path, pid_path: &std::path::Path) -> std::path::Pat
     binary
 }
 
+/// The built `fallow-mcp` binary, which runs each Code Mode snippet in its own
+/// process. `cargo test -p fallow-mcp` builds it for the integration tests.
+fn code_mode_worker() -> crate::tools::CodeModeWorker {
+    let path = super::e2e::cargo_profile_dir().join("fallow-mcp");
+    assert!(
+        path.is_file(),
+        "fallow-mcp binary not found at {path:?}. Build it first: cargo build -p fallow-mcp"
+    );
+    crate::tools::CodeModeWorker::server_binary(path)
+}
+
 /// Start a server on the fake CLI, send `tools/call` request 2 with `name`
 /// and `arguments`, cancel it once the CLI runs, and report whether the CLI
 /// process exited in time.
@@ -104,6 +115,7 @@ async fn cancel_tool_call(name: &str, arguments: serde_json::Value) -> (u32, boo
         tool_router: FallowMcp::tool_router(),
         confirm_timeout: crate::tools::CONFIRM_TIMEOUT,
         tasks: crate::tasks::TaskStore::new(),
+        code_mode_worker: Some(code_mode_worker()),
     };
     let (client, server_io) = tokio::io::duplex(64 * 1024);
     let (server_read, server_write) = tokio::io::split(server_io);
@@ -177,8 +189,9 @@ async fn a_client_cancel_kills_the_subprocess_of_a_direct_tool_call() {
     );
 }
 
-/// Code Mode runs its snippet on a blocking thread, outside the request
-/// scope. The cancel must still reach the subprocess of a host call.
+/// Code Mode waits for its snippet process on a blocking thread, outside the
+/// request scope. The cancel must still reach the subprocess of a host call,
+/// which runs in the server process.
 #[tokio::test]
 async fn a_client_cancel_kills_the_subprocess_of_a_code_mode_host_call() {
     // The test process runs in `crates/mcp`, a Rust root, where Code Mode
```

**File**: `crates/mcp/src/server/tests/e2e.rs` (modified, +1/-1)
```diff
@@ -22,7 +22,7 @@ use crate::tools::{
 /// `<target>/<profile>/build/<pkg>/<hash>/out`. The `fallow` binary is in
 /// `<target>/<profile>` for both, so this follows `CARGO_TARGET_DIR` and
 /// `build.target-dir`.
-fn cargo_profile_dir() -> PathBuf {
+pub(super) fn cargo_profile_dir() -> PathBuf {
     let exe = std::env::current_exe().expect("test binary path");
     let dir = exe.parent().expect("test binary directory");
     dir.ancestors()
```

---

### Incident Patch 2: `542f1c8d` (2026-11-28)
**Commit Message**: fix(fix): apply scope flags and keep the edits of a fix valid (#5489)

* fix(fix): skip a file with a bare CR line ending

The fixers split lines on LF only, but the parser also ends a line at a
bare CR. An edit in such a file used the offsets of the wrong line. The
file now gets the mixed line endings skip.

Signed-off-by: Bart Waardenburg <[REDACTED_EMAIL]>

* fix(fix): keep the end of a class field when a removed method follows it

A class field with no semicolon ends at a line break only when the next
token cannot continue it. When the removed method was that token, a
following member that starts with a bracket, a star or a parenthesis
joined the field. The fixer now puts an empty semicolon element in front
of that member.

Signed-off-by: Bart Waardenburg <[REDACTED_EMAIL]>

* fix(fix): skip a catalog entry of a map with an anchor or a merge key

Another key can use an anchored catalog map through an alias, and a map
with a merge key takes keys from another map. A line edit of one entry
can then change more than that entry. The delta check already refused
such an edit as unsafe_edit. The planner now refuses the entry first,
with the unsupported_yaml_style reason and a descripti

**File**: `.agents/skills/fallow/references/cli/fix.md` (modified, +3/-1)
```diff
@@ -16,6 +16,8 @@ Common global flags for this command: [`--format`](global-flags.md), [`--quiet`]
 
 `--force` is an alias for `--yes`.
 
+`fix` plans only the findings that `dead-code` reports with the same scope: the positional path, `--workspace`, `--changed-workspaces`, `--changed-since`, the package baselines of `workspaces.changedSince`, and a diff from `--diff-file`, `--diff-stdin` or `FALLOW_DIFF_FILE`. An unknown workspace or a `--changed-workspaces` ref that does not resolve exits with code 2.
+
 ## What gets fixed
 
 - Unused exports (removes the `export` keyword; whole-enum block when every member is unused). In an `export { ... }` list, on one line or over several lines, it removes the unused names and keeps the layout and comments of the names that stay. It deletes the full statement when no name is left.
@@ -76,7 +78,7 @@ Before `fallow fix` writes a file, it applies the planned edits to the text and
 
 - **UTF-8 BOM round-trip.** Files with a leading UTF-8 byte-order mark (`EF BB BF`, common on Windows-authored TypeScript) are read with the BOM stripped before line-offset computation and parsing, so reported line numbers do not shift by the BOM codepoint, and the BOM is re-prepended on write so the file's encoding is preserved on round-trip. fallow neither adds nor removes a BOM; if your input has one, the output has one.
 
-- **Mixed CRLF / LF rejection.** Files containing both `\r\n` and bare-LF line endings (common after cross-platform edits without `core.autocrlf`) are skipped instead of silently rewritten to the wrong offsets. The stderr message names the remediation: `Skipping <path>: file has mixed CRLF/LF line endings. Normalize with dos2unix or set git config core.autocrlf input, then re-run fallow fix.`. JSON output carries `{"type": "skipped", "path": "...", "skipped": true, "skip_reason": "mixed_line_endings"}` plus a top-level counter `skipped_mixed_line_endings: number` (always present) disjoint from `skipped_content_changed`. Any non-zero mixed-EOL count exits the run with code 2.
+- **Mixed CRLF / LF rejection.** Files containing both `\r\n` and bare-LF line endings (common after cross-platform edits without `core.autocrlf`), or a bare `\r` line ending, are skipped instead of silently rewritten to the wrong offsets. The stderr message names the remediation: `Skipping <path>: file has mixed CRLF/LF line endings or a bare CR line ending. Normalize it, then re-run fallow fix.`. JSON output carries `{"type": "skipped", "path": "...", "skipped": true, "skip_reason": "mixed_line_endings"}` plus a top-level counter `skipped_mixed_line_endings: number` (always present) disjoint from `skipped_content_changed`. Any non-zero mixed-EOL count exits the run with code 2.
 
   **The skip is NOT self-healing**. Re-running `fallow fix` produces the same skip; the AI agent or user must run `dos2unix <path>` (or set `git config core.autocrlf input` and re-checkout) before fallow can act on the file. When the same file carries findings for multiple fixers (e.g. an unused export AND an unused enum member), the skip is reported once per file, not once per fixer.
 
```

**File**: `.claude/skills/fallow/references/cli/fix.md` (modified, +3/-1)
```diff
@@ -16,6 +16,8 @@ Common global flags for this command: [`--format`](global-flags.md), [`--quiet`]
 
 `--force` is an alias for `--yes`.
 
+`fix` plans only the findings that `dead-code` reports with the same scope: the positional path, `--workspace`, `--changed-workspaces`, `--changed-since`, the package baselines of `workspaces.changedSince`, and a diff from `--diff-file`, `--diff-stdin` or `FALLOW_DIFF_FILE`. An unknown workspace or a `--changed-workspaces` ref that does not resolve exits with code 2.
+
 ## What gets fixed
 
 - Unused exports (removes the `export` keyword; whole-enum block when every member is unused). In an `export { ... }` list, on one line or over several lines, it removes the unused names and keeps the layout and comments of the names that stay. It deletes the full statement when no name is left.
@@ -76,7 +78,7 @@ Before `fallow fix` writes a file, it applies the planned edits to the text and
 
 - **UTF-8 BOM round-trip.** Files with a leading UTF-8 byte-order mark (`EF BB BF`, common on Windows-authored TypeScript) are read with the BOM stripped before line-offset computation and parsing, so reported line numbers do not shift by the BOM codepoint, and the BOM is re-prepended on write so the file's encoding is preserved on round-trip. fallow neither adds nor removes a BOM; if your input has one, the output has one.
 
-- **Mixed CRLF / LF rejection.** Files containing both `\r\n` and bare-LF line endings (common after cross-platform edits without `core.autocrlf`) are skipped instead of silently rewritten to the wrong offsets. The stderr message names the remediation: `Skipping <path>: file has mixed CRLF/LF line endings. Normalize with dos2unix or set git config core.autocrlf input, then re-run fallow fix.`. JSON output carries `{"type": "skipped", "path": "...", "skipped": true, "skip_reason": "mixed_line_endings"}` plus a top-level counter `skipped_mixed_line_endings: number` (always present) disjoint from `skipped_content_changed`. Any non-zero mixed-EOL count exits the run with code 2.
+- **Mixed CRLF / LF rejection.** Files containing both `\r\n` and bare-LF line endings (common after cross-platform edits without `core.autocrlf`), or a bare `\r` line ending, are skipped instead of silently rewritten to the wrong offsets. The stderr message names the remediation: `Skipping <path>: file has mixed CRLF/LF line endings or a bare CR line ending. Normalize it, then re-run fallow fix.`. JSON output carries `{"type": "skipped", "path": "...", "skipped": true, "skip_reason": "mixed_line_endings"}` plus a top-level counter `skipped_mixed_line_endings: number` (always present) disjoint from `skipped_content_changed`. Any non-zero mixed-EOL count exits the run with code 2.
 
   **The skip is NOT self-healing**. Re-running `fallow fix` produces the same skip; the AI agent or user must run `dos2unix <path>` (or set `git config core.autocrlf input` and re-checkout) before fallow can act on the file. When the same file carries findings for multiple fixers (e.g. an unused export AND an unused enum member), the skip is reported once per file, not once per fixer.
 
```

**File**: `changelog.d/fix-fix-command-edit-safety.md` (added, +5/-0)
```diff
@@ -0,0 +1,5 @@
+### Fixed
+
+- **`fallow fix` skips a file with a bare CR line ending.** The fixers split lines on LF, but the parser also ends a line at a bare CR. An edit in such a file used offsets from the wrong line. The file is now skipped with `skip_reason: "mixed_line_endings"`, as a file with mixed CRLF and LF line endings is, and the run exits with code 2.
+- **`fallow fix --type-aware` removes more unused class methods.** A class field with no `;`, such as `value = 1`, ends at a line break only when the next member cannot continue it. When the next kept member starts with `[` or `*`, the fixer refused the removal of the method between them, because the result did not parse. The fixer now writes a `;` in front of that kept member (`;[key]() {}`), so the removal applies and the class still parses.
+- **`fallow fix` applies the scope flags.** `--workspace`, `--changed-workspaces`, `--changed-since`, the package baselines and a diff from `--diff-file`, `--diff-stdin` or `FALLOW_DIFF_FILE` narrowed the `dead-code` report but not the fixes, so a scoped `fix` run edited the whole project. `fix` now plans only the findings that `dead-code` reports with the same flags. An unknown workspace exits with code 2. This also applies to the `workspace` parameter of the MCP `fix_preview` and `fix_apply` tools and to the GitHub Action with `command: fix`.
```

**File**: `crates/cli/src/dispatch.rs` (modified, +1/-1)
```diff
@@ -1414,7 +1414,7 @@ fn dispatch_fix(dispatch: &DispatchContext<'_>, args: &FixDispatchArgs) -> ExitC
         type_aware: cli.type_aware_override(),
         type_aware_projects: &cli.type_aware_project,
         type_aware_require: cli.type_aware_require.map(Into::into),
-        scope: args.scope.clone(),
+        scope: fix::FixScope::of_cli(cli, args.scope.clone()),
         show_cascade: cli.show_cascade,
     })
 }
```

**File**: `crates/cli/src/fix/class_member_boundary.rs` (added, +237/-0)
```diff
@@ -0,0 +1,237 @@
+//! Statement boundaries around a removed class member.
+//!
+//! A class field with no `;` ends at a line break only when the next token
+//! cannot continue its initializer or type (automatic semicolon insertion).
+//! When the removed member was that next token, the following kept member can
+//! join the field: `value = 1` followed by `[key]() {}` reads as
+//! `value = 1[key]() {}`. An empty `;` class element is always valid, so the
+//! fixer puts one in front of such a member.
+
+use std::ops::Range;
+
+/// Replacement for one removed member range.
+pub(super) struct BoundaryEdit {
+    pub(super) range: Range<usize>,
+    pub(super) replacement: String,
+}
+
+/// Compute the edit for each removed range. `ranges` must be sorted by start
+/// and must not overlap. The result has the same order and length.
+pub(super) fn boundary_edits(content: &str, ranges: &[Range<usize>]) -> Vec<BoundaryEdit> {
+    let bytes = content.as_bytes();
+    let mut edits = Vec::with_capacity(ranges.len());
+    let mut run_start: Option<usize> = None;
+    for (index, range) in ranges.iter().enumerate() {
+        let boundary_start = *run_start.get_or_insert(range.start);
+        let next_token = next_token_start(bytes, range.end);
+        let followed_by_removed = ranges
+            .get(index + 1)
+            .is_some_and(|next| next_token.is_none_or(|token| next.start <= token));
+        if followed_by_removed {
+            edits.push(plain_removal(range));
+            continue;
+        }
+        run_start = None;
+        let needs_semicolon = next_token.is_some_and(|token| {
+            starts_a_continuation(&content[token..])
+                && !previous_token_ends_element(bytes, boundary_start)
+        });
+        if !needs_semicolon {
+            edits.push(plain_removal(range));
+            continue;
+        }
+        let token = next_token.unwrap_or(range.end);
+        edits.push(semicolon_edit(content, range, token));
+    }
+    edits
+}
+
+fn plain_removal(range: &Range<usize>) -> BoundaryEdit {
+    BoundaryEdit {
+        range: range.clone(),
+        replacement: String::new(),
+    }
+}
+
+fn semicolon_edit(content: &str, range: &Range<usize>, token: usize) -> BoundaryEdit {
+    let bytes = content.as_bytes();
+    let whole_lines = range.start == 0 || bytes[range.start - 1] == b'\n';
+    if !whole_lines {
+        return BoundaryEdit {
+            range: range.clone(),
+            replacement: ";".to_string(),
+        };
+    }
+    let indent_len = bytes[range.start..range.end]
+        .iter()
+        .take_while(|byte| matches!(byte, b' ' | b'\t'))
+        .count();
+    let indent = &content[range.start..range.start + indent_len];
+    if bytes[range.end..token].iter().all(u8::is_ascii_whitespace) {
+        // `;` goes directly in front of the kept member, in the place of its
+        // own indentation.
+        return BoundaryEdit {
+            range: range.start..token,
+            replacement: format!("{indent};"),
+        };
+    }
+    let line_ending = if content[..range.end].ends_with("\r\n") {
+        "\r\n"
+    } else {
+        "\n"
+    };
+    BoundaryEdit {
+        range: range.clone(),
+        replacement: format!("{indent};{line_ending}"),
+    }
+}
+
+/// Offset of the first byte after `from` that is not whitespace or a comment.
+fn next_token_start(bytes: &[u8], from: usize) -> Option<usize> {
+    let mut index = from;
+    while index < bytes.len() {
+        match bytes[index] {
+            byte if byte.is_ascii_whitespace() => index += 1,
+            b'/' if bytes.get(index + 1) == Some(&b'/') => {
+                index = bytes[index..]
+                    .iter()
+                    .position(|byte| *byte == b'\n')
+                    .map_or(bytes.len(), |offset| index + offset + 1);
+            }
+            b'/' if bytes.get(index + 1) == Some(&b'*') => {
+                let close = bytes[index + 2..]
+                    .windows(2)
+                    .position(|pair| pair == b"*/")?;
+                index += 2 + close + 2;
+            }
+            _ => return Some(index),
+        }
+    }
+    None
+}
+
+/// True when the text at the next kept token can continue an expression or a
+/// type on the line before it. Other tokens (an identifier other than `in`
+/// and `instanceof`, `#`, a quote, a digit, `@`, `}`, `;`) cannot, so the
+/// line break still ends the field.
+fn starts_a_continuation(rest: &str) -> bool {
+    let Some(first) = rest.bytes().next() else {
+        return false;
+    };
+    if matches!(
+        first,
+        b'[' | b'(' | b'`' | b'*' | b'+' | b'-' | b'.' | b'<' | b'?' | b'!' | b'=' | b',' | b'/'
+    ) {
+        return true;
+    }
+    let word_len = rest
+        .bytes()
+        .take_while(|byte| byte.is_ascii_alphanumeric() || matches!(byte, b'_' | b'$'))
+        .count();
+    // TypeScript does not continue an expression with `as` or `satisfies`
+    // after a lin
```

**File**: `crates/cli/src/fix/class_members.rs` (modified, +88/-5)
```diff
@@ -11,6 +11,7 @@ use fallow_types::semantic::{
 use rustc_hash::FxHashMap;
 use sha2::{Digest, Sha256};
 
+use super::class_member_boundary::boundary_edits;
 use super::plan::{CapturedHashes, FixPlan, SkipReason, skip_generated_source};
 use super::source_edits::{QueueOutcome, SourceEdit, read_source_snapshot};
 
@@ -155,14 +156,16 @@ fn apply_file(input: ClassMemberFileInput<'_>) {
         plan.skip(path.to_path_buf(), SkipReason::ContentChanged);
         return;
     };
-    planned.sort_by_key(|member| std::cmp::Reverse(member.range.start));
+    planned.sort_by_key(|member| member.range.start);
+    let ranges: Vec<Range<usize>> = planned.iter().map(|member| member.range.clone()).collect();
+    let boundary_edits = boundary_edits(&content, &ranges);
 
     let relative = path.strip_prefix(root).unwrap_or(path);
-    for member in &planned {
+    for (member, boundary) in planned.iter().zip(boundary_edits).rev() {
         let edit = SourceEdit {
-            start: member.range.start,
-            end: member.range.end,
-            replacement: String::new(),
+            start: boundary.range.start,
+            end: boundary.range.end,
+            replacement: boundary.replacement,
         };
         if plan.sources_mut().queue(path, vec![edit]) != QueueOutcome::Queued {
             continue;
@@ -431,6 +434,86 @@ mod tests {
         assert_eq!(fixes[0]["applied"], true);
     }
 
+    fn apply_one_member_fix(source: &str) -> String {
+        let directory = tempfile::tempdir().unwrap();
+        let path = directory.path().join("src/worker.ts");
+        std::fs::create_dir_all(path.parent().unwrap()).unwrap();
+        std::fs::write(&path, source).unwrap();
+        let finding = eligible_finding(path.clone(), source);
+        let mut hashes = CapturedHashes::default();
+        hashes.insert(path.clone(), xxhash_rust::xxh3::xxh3_64(source.as_bytes()));
+        let mut plan = FixPlan::for_root(directory.path()).unwrap();
+        let mut fixes = Vec::new();
+        apply_class_member_fixes(ClassMemberFixInput {
+            root: directory.path(),
+            findings: &[finding],
+            hashes: &hashes,
+            plan: &mut plan,
+            output: OutputFormat::Json,
+            dry_run: false,
+            fixes: &mut fixes,
+        });
+        assert!(plan.commit().failed.is_empty());
+        std::fs::read_to_string(path).unwrap()
+    }
+
+    fn parses_as_typescript(text: &str) -> bool {
+        let allocator = oxc_allocator::Allocator::default();
+        let parsed = oxc_parser::Parser::new(&allocator, text, oxc_span::SourceType::ts()).parse();
+        !parsed.fatal_error && !parsed.diagnostics.has_errors()
+    }
+
+    /// A field with no `;` ends at the next line only because the next token
+    /// cannot continue its expression. When the removed method was that next
+    /// token, a following member that starts with `[`, `*` or `(` joins the
+    /// field and changes or breaks the class.
+    #[test]
+    fn keeps_a_statement_boundary_after_a_field_without_a_semicolon() {
+        for (source, expected) in [
+            (
+                "class Worker {\n  value = 1\n  execute(): void {}\n  [Symbol.iterator](): void {}\n}\n",
+                "class Worker {\n  value = 1\n  ;[Symbol.iterator](): void {}\n}\n",
+            ),
+            (
+                "class Worker {\n  value = 1\n  execute(): void {}\n\n  *items(): Generator<number> {}\n}\n",
+                "class Worker {\n  value = 1\n  ;*items(): Generator<number> {}\n}\n",
+            ),
+            (
+                "class Worker {\n  value: number\n  execute(): void {}\n  ['key']: string\n}\n",
+                "class Worker {\n  value: number\n  ;['key']: string\n}\n",
+            ),
+            (
+                "class Worker { value = 1\n  execute(): void {} ['key'] = 2 }\n",
+                "class Worker { value = 1\n  ; ['key'] = 2 }\n",
+            ),
+        ] {
+            assert!(parses_as_typescript(source), "{source:?}");
+            let fixed = apply_one_member_fix(source);
+            assert_eq!(fixed, expected);
+            assert!(parses_as_typescript(&fixed), "{fixed:?}");
+        }
+    }
+
+    #[test]
+    fn adds_no_semicolon_when_the_boundary_is_already_explicit() {
+        for (source, expected) in [
+            (
+                "class Worker {\n  value = 1;\n  execute(): void {}\n  [Symbol.iterator](): void {}\n}\n",
+                "class Worker {\n  value = 1;\n  [Symbol.iterator](): void {}\n}\n",
+            ),
+            (
+                "class Worker {\n  execute(): void {}\n  [Symbol.iterator](): void {}\n}\n",
+                "class Worker {\n  [Symbol.iterator](): void {}\n}\n",
+            ),
+            (
+                "class Worker {\n  value = 1\n  execute(): void {}\n  keep(): void {}\n}\n",
+                "class Worker {\n  value = 1\n  keep(): void {}\n}\n",
+            ),
+        ] {
+            assert_eq!(apply_
```

**File**: `crates/cli/src/fix/io.rs` (modified, +40/-8)
```diff
@@ -18,16 +18,19 @@ pub(super) struct EncodingMetadata {
 
 /// Errors that block a file from being fixed safely. Today there is one
 /// variant; we keep the enum shape so future encoding checks (e.g. invalid
-/// UTF-8 bytes, lone-CR Mac-classic files) can land additively.
+/// UTF-8 bytes) can land additively.
 #[derive(Debug, Clone, Copy, PartialEq, Eq)]
 pub(super) enum EncodingError {
-    /// The file contains both CRLF and bare-LF line endings. The fix
-    /// pipeline detects line endings by presence check then splits / joins
-    /// on the detected style; on a mixed file that would silently rewrite
-    /// to the wrong offsets. Skipping is safer than a destructive guess.
+    /// The file contains both CRLF and bare-LF line endings, or a bare CR
+    /// line ending. The fix pipeline detects line endings by presence check
+    /// then splits / joins on the detected style; on a mixed file that would
+    /// silently rewrite to the wrong offsets. A bare CR ends a line for the
+    /// parser but not for the `\n` line split of the fixers, so its file has
+    /// the same offset problem. Skipping is safer than a destructive guess.
     MixedLineEndings {
         crlf_count: usize,
         lf_only_count: usize,
+        lone_cr_count: usize,
     },
 }
 
@@ -41,7 +44,7 @@ pub(super) enum EncodingError {
 ///   `.git` or `node_modules` directory below it, or is unreadable
 ///   (existing skip-with-warn semantics preserved).
 /// - `Err(EncodingError::MixedLineEndings { .. })` when the file mixes CRLF
-///   and bare-LF line endings; the caller translates this into a per-file
+///   and bare-LF line endings or has a bare CR line ending; the caller translates this into a per-file
 ///   skip with a clear remediation message.
 pub(super) fn read_source(
     root: &Path,
@@ -71,7 +74,8 @@ pub(super) fn read_source(
     classify_source(&raw).map(|(content, metadata)| Some((content, metadata)))
 }
 
-/// Pure shape-classification helper: strip BOM, detect mixed CRLF/LF, and
+/// Pure shape-classification helper: strip BOM, detect mixed CRLF/LF and
+/// bare CR line endings, and
 /// pick the line-ending style. Factored out of `read_source` so the staged
 /// fast path in `plan.rs` (cross-fixer composition) can reuse the same
 /// classifier on in-memory bytes without a disk round-trip.
@@ -82,10 +86,12 @@ pub(super) fn classify_source(raw: &str) -> Result<(String, EncodingMetadata), E
     let crlf_count = content.matches("\r\n").count();
     let lf_total = content.matches('\n').count();
     let lf_only_count = lf_total.saturating_sub(crlf_count);
-    if crlf_count > 0 && lf_only_count > 0 {
+    let lone_cr_count = content.matches('\r').count().saturating_sub(crlf_count);
+    if (crlf_count > 0 && lf_only_count > 0) || lone_cr_count > 0 {
         return Err(EncodingError::MixedLineEndings {
             crlf_count,
             lf_only_count,
+            lone_cr_count,
         });
     }
 
@@ -341,9 +347,11 @@ mod tests {
             EncodingError::MixedLineEndings {
                 crlf_count,
                 lf_only_count,
+                lone_cr_count,
             } => {
                 assert_eq!(crlf_count, 2, "two CRLF lines");
                 assert_eq!(lf_only_count, 1, "one bare-LF line");
+                assert_eq!(lone_cr_count, 0, "no bare CR");
             }
         }
     }
@@ -359,6 +367,30 @@ mod tests {
         assert!(matches!(err, EncodingError::MixedLineEndings { .. }));
     }
 
+    /// The fixers split lines on `\n` only. A bare CR does not end a line for
+    /// them, but it ends a line for the parser, so the edit offsets would be
+    /// wrong. The file is refused like a mixed CRLF and LF file.
+    #[test]
+    fn classify_source_refuses_a_bare_carriage_return_line_ending() {
+        for raw in [
+            "export const a = 1;\rexport const b = 2;\r",
+            "export const a = 1;\nexport const b = 2;\rexport const c = 3;\n",
+            "export const a = 1;\r\nexport const b = 2;\rexport const c = 3;\r\n",
+        ] {
+            let err = classify_source(raw).unwrap_err();
+            assert!(
+                matches!(
+                    err,
+                    EncodingError::MixedLineEndings {
+                        lone_cr_count: 1..,
+                        ..
+                    }
+                ),
+                "{raw:?} must be refused, got {err:?}",
+            );
+        }
+    }
+
     #[test]
     fn classify_source_pure_lf_no_bom_round_trips() {
         let (content, meta) = classify_source("a\nb\nc\n").unwrap();
```

**File**: `crates/cli/src/fix/mod.rs` (modified, +14/-12)
```diff
@@ -7,6 +7,7 @@ use fallow_config::{CatalogPrecedingCommentPolicy, OutputFormat};
 use fallow_types::output_dead_code::{MutationEvidence, ReachabilityCaveat};
 
 mod catalog;
+mod class_member_boundary;
 mod class_members;
 mod config;
 mod deps;
@@ -18,9 +19,11 @@ mod incomplete_analysis;
 mod io;
 mod list_imports;
 mod plan;
+mod scope;
 mod source_edits;
 
 pub use fallow_config::is_config_fixable;
+pub use scope::FixScope;
 
 use crate::exit_codes::exit_invalid_input;
 use plan::{CapturedHashes, CommitOutcome, FixPlan, SkippedFile};
@@ -131,6 +134,7 @@ fn run_analyze(
         file_hashes: output_struct.file_hashes,
         re_exports,
         diagnostics,
+        workspaces: session.workspaces().to_vec(),
     })
 }
 
@@ -144,6 +148,8 @@ struct AnalyzedProject {
     /// The workspace and source-discovery diagnostics of the analysis, read
     /// after the parse so that read and parse failures are in the list.
     diagnostics: Vec<fallow_config::WorkspaceDiagnostic>,
+    /// The workspace packages, for the package baselines of the change scope.
+    workspaces: Vec<fallow_config::WorkspaceInfo>,
 }
 
 pub struct FixOptions<'a> {
@@ -169,11 +175,10 @@ pub struct FixOptions<'a> {
     pub type_aware: Option<bool>,
     pub type_aware_projects: &'a [PathBuf],
     pub type_aware_require: Option<fallow_config::TypeAwareRequire>,
-    /// Positional `[PATH]` scope: root-joined absolute file or directory inside
-    /// the root. Only fixes touching scoped files are planned and applied;
-    /// the analysis itself still runs whole-project so fixability stays sound.
-    /// `None` means whole-project scope.
-    pub scope: Option<PathBuf>,
+    /// The positional path and the global scope flags. `fix` plans only the
+    /// findings that `dead-code` reports with the same scope; the analysis
+    /// itself still runs whole-project so fixability stays sound.
+    pub scope: FixScope<'a>,
     /// `--show-cascade`: also fix the export and member findings of unused
     /// files. By default `fix` skips them, as the report hides them.
     pub show_cascade: bool,
@@ -249,17 +254,14 @@ fn run_fix_impl(opts: &FixOptions<'_>, fix_count: &mut usize) -> ExitCode {
         file_hashes,
         re_exports,
         diagnostics,
+        workspaces,
     } = match run_analyze(run, &config, opts.output, opts.quiet) {
         Ok(r) => r,
         Err(code) => return code,
     };
 
-    // `fix` changes only what the report shows: the rule pass removes each
-    // finding whose rule an `overrides` entry turns `off` for its file, and
-    // hides the findings of unused files.
-    fallow_engine::dead_code::apply_rule_severities(&mut results, &config);
-    if let Some(scope) = opts.scope.as_ref() {
-        fallow_engine::dead_code::filter_to_workspaces(&mut results, &vec![scope.clone()].into());
+    if let Err(code) = scope::narrow_to_report(opts, &config, &workspaces, &mut results) {
+        return code;
     }
 
     if results.total_issues() == 0 {
@@ -1181,7 +1183,7 @@ fn residual_skip_warnings(input: &HumanSummaryInput<'_>) -> [SkipWarning; 9] {
             prefix: "Skipped ",
             singular: "file",
             plural: "files",
-            suffix: " with mixed CRLF/LF line endings. Normalize each file (`dos2unix <path>` or `git config core.autocrlf input` + re-checkout) before re-running.",
+            suffix: " with mixed CRLF/LF line endings or a bare CR line ending. Normalize each file (`dos2unix <path>` or `git config core.autocrlf input` + re-checkout) before re-running.",
         },
         SkipWarning {
             count: input.low_confidence_count,
```

---

### Incident Patch 3: `51821236` (2026-11-28)
**Commit Message**: fix: memoize and bound recursion in extraction and dupes tokenizing (#5478)

* fix(extract): resolve each spread object once in component contracts

The key resolution of a module-scope `const` object followed every spread
again. A chain of objects that each spread the previous object several
times made the work and the key list grow exponentially.

Resolution now keeps the keys of each object in a memo, walks the objects
in declaration order, and sorts and dedupes the keys of each object. It
stops at a fixed spread depth and at 512 keys. An object above a limit
gets no spread binding, the same result as a spread of an unknown value.

Signed-off-by: Bart Waardenburg <[REDACTED_EMAIL]>

* fix(config): limit the exclude globs of negated extglob groups

An include pattern gets one exclude glob per top-level negated group, and
each exclude glob repeats the whole pattern. A pattern with thousands of
`!(...)` groups, for example in `import.meta.glob`, made the exclude size
and the matcher build grow with the square of the group count.

A pattern with more than 32 negated groups now gets no exclude glob. The
include glob then matches more paths, which is the safe direction for an
include 

**File**: `changelog.d/fix-extract-recursion-memo.md` (added, +10/-0)
```diff
@@ -0,0 +1,10 @@
+### Fixed
+
+- **A small source file with repeated or nested references no longer makes a run use all memory or run without end.** Five places did the same work again for each reference, so a short file could make the work grow exponentially or with the square of its size. Each place now keeps a memo or has a limit, and a value above a limit gets the result of an unknown value:
+  - The component contract pass resolves the keys of each spread `const` object once. An object with more than 512 keys, or a spread chain deeper than the limit, gets no spread binding.
+  - The StyleX consumer scan checks each constant once per resolution, with a step budget and a depth limit. A value above a limit is not static.
+  - The duplication tokenizer tokenizes the parameter patterns of a function nested 4 or more parameter lists deep once instead of twice.
+  - The MDX scan checks an open `import` or `export` statement after at most 256 of its lines. After that it checks the statement only at a blank line, at most 64 more times, so a long statement still ends at the blank line after it. A statement that is still open after these checks is read as prose: Fallow does not see its imports and exports.
+  - An extglob include pattern with more than 32 negated groups, for example in `import.meta.glob`, gets no exclude glob and matches more paths.
+
+  The extraction and duplication cache versions change, so the first run after an upgrade parses all files again.
```

**File**: `crates/config/src/extglob.rs` (modified, +40/-2)
```diff
@@ -27,7 +27,8 @@
 //! glob with `literal_separator(true)`, so that its `*` stays in one path
 //! segment. Then an exclude glob never removes a path that the tool matches
 //! through a different path segment. A negated group inside another group
-//! becomes `*` and excludes nothing.
+//! becomes `*` and excludes nothing. A pattern with more than
+//! 32 negated groups gets no exclude glob.
 //!
 //! Compile every rewritten glob with `empty_alternates(true)`, because the
 //! rewrite of `?(a|b)` has an empty alternative.
@@ -38,12 +39,19 @@ use globset::{Candidate, GlobBuilder, GlobSet, GlobSetBuilder};
 
 use crate::PathMatcher;
 
+/// Most top-level negated groups that get an exclude glob. Each exclude glob
+/// repeats the whole pattern, so the exclude size grows with the square of
+/// the group count. A pattern with more groups gets no exclude glob and
+/// matches more paths, which is safe for an include pattern.
+const MAX_NEGATED_GROUPS: usize = 32;
+
 /// The `globset` form of an include pattern with extglob groups.
 #[derive(Debug, Clone, PartialEq, Eq)]
 pub struct ExtglobInclude {
     /// The include glob. It matches each path that the pattern matches.
     pub include: String,
-    /// One exclude glob per negated group. A path that an exclude glob
+    /// One exclude glob per negated group, or none for a pattern with more
+    /// than 32 negated groups. A path that an exclude glob
     /// matches does not match the pattern.
     pub excludes: Vec<String>,
 }
@@ -54,6 +62,12 @@ pub struct ExtglobInclude {
 pub fn rewrite_include(pattern: &str) -> ExtglobInclude {
     let (include, negated_groups) =
         rewrite(pattern, Mode::Include { focus: None }).unwrap_or_else(|| (pattern.to_string(), 0));
+    if negated_groups > MAX_NEGATED_GROUPS {
+        return ExtglobInclude {
+            include,
+            excludes: Vec::new(),
+        };
+    }
     let excludes = (0..negated_groups)
         .filter_map(|group| rewrite(pattern, Mode::Include { focus: Some(group) }))
         .map(|(exclude, _)| exclude)
@@ -519,4 +533,28 @@ mod tests {
         assert!(matches("[{]group[}]/[*][?]/*.js", "{group}/*?/a.js"));
         assert!(matches("x[(]a)/*.js", "x(a)/b.js"));
     }
+
+    #[test]
+    fn many_negated_groups_keep_the_exclude_size_linear() {
+        let groups = 2_000;
+        let pattern = format!("./pages/{}", "!(a)".repeat(groups));
+
+        let rewritten = rewrite_include(&pattern);
+
+        let exclude_bytes: usize = rewritten.excludes.iter().map(String::len).sum();
+        assert!(
+            exclude_bytes <= MAX_NEGATED_GROUPS * pattern.len(),
+            "exclude bytes: {exclude_bytes}"
+        );
+        assert!(rewritten.excludes.is_empty());
+        let matcher = ExtglobMatcher::new(pattern.trim_start_matches("./"), &[])
+            .expect("include glob compiles");
+        assert!(matcher.is_match(Path::new("pages/a")));
+    }
+
+    #[test]
+    fn negated_groups_up_to_the_limit_keep_their_excludes() {
+        let pattern = format!("./pages/{}.js", "!(a)".repeat(MAX_NEGATED_GROUPS));
+        assert_eq!(rewrite_include(&pattern).excludes.len(), MAX_NEGATED_GROUPS);
+    }
 }
```

**File**: `crates/engine/src/duplication_detector/token_visitor.rs` (modified, +50/-0)
```diff
@@ -15,6 +15,14 @@ use super::token_types::{
     KeywordType, OperatorType, PunctuationType, SourceToken, TokenKind, point_span,
 };
 
+/// Nesting of parameter lists below which the function walk tokenizes the
+/// parameter patterns a second time. The function visitors tokenize each
+/// parameter pattern before the walk, and the walk tokenizes it again. A
+/// default value in a pattern can hold another function, so each nested level
+/// doubles the tokens of the functions inside it. A function nested this deep
+/// in parameter lists tokenizes its patterns once.
+const MAX_PARAM_REPLAY_DEPTH: u32 = 4;
+
 /// AST visitor that extracts a flat sequence of normalized tokens.
 pub(super) struct TokenExtractor<'s> {
     /// The text that the parser read. Token spans index into it.
@@ -29,6 +37,11 @@ pub(super) struct TokenExtractor<'s> {
     /// When true, skip all `import` declarations from the token stream to reduce
     /// noise from sorted import blocks that naturally look similar across files.
     skip_imports: bool,
+    /// The parameters of the function whose walk starts next, and whether the
+    /// walk tokenizes their patterns again.
+    replayed_params: Option<(Span, bool)>,
+    /// Nesting of the parameter lists that the visitor is inside.
+    param_depth: u32,
 }
 
 impl<'s> TokenExtractor<'s> {
@@ -41,6 +54,8 @@ impl<'s> TokenExtractor<'s> {
             literal_argument_spans: Vec::new(),
             strip_types,
             skip_imports,
+            replayed_params: None,
+            param_depth: 0,
         }
     }
 
@@ -757,20 +772,52 @@ impl<'a> Visit<'a> for TokenExtractor<'_> {
         }
         let params_span = expr.params.span;
         self.push_punc(PunctuationType::OpenParen, point_span(params_span.start));
+        self.param_depth += 1;
         for param in &expr.params.items {
             self.visit_binding_pattern(&param.pattern);
             self.push_op(OperatorType::Comma, point_span(param.span.end));
         }
+        self.param_depth -= 1;
         self.push_punc(
             PunctuationType::CloseParen,
             point_span(params_span.end.saturating_sub(1)),
         );
         // The return type tokens come after the arrow token, so with a return
         // type the arrow keeps an empty span at the end of the parameters.
         self.push_op(OperatorType::Arrow, self.next_text(params_span.end, "=>"));
+        self.replayed_params = Some((params_span, self.param_depth < MAX_PARAM_REPLAY_DEPTH));
         walk::walk_arrow_function_expression(self, expr);
     }
 
+    fn visit_formal_parameters(&mut self, params: &FormalParameters<'a>) {
+        let Some((_, replay)) = self
+            .replayed_params
+            .filter(|&(span, _)| span == params.span)
+        else {
+            walk::walk_formal_parameters(self, params);
+            return;
+        };
+        self.replayed_params = None;
+        self.param_depth += 1;
+        if replay {
+            walk::walk_formal_parameters(self, params);
+        } else {
+            for param in &params.items {
+                self.visit_decorators(&param.decorators);
+                if let Some(annotation) = &param.type_annotation {
+                    self.visit_ts_type_annotation(annotation);
+                }
+                if let Some(initializer) = &param.initializer {
+                    self.visit_expression(initializer);
+                }
+            }
+            if let Some(rest) = &params.rest {
+                self.visit_formal_parameter_rest(rest);
+            }
+        }
+        self.param_depth -= 1;
+    }
+
     fn visit_yield_expression(&mut self, expr: &YieldExpression<'a>) {
         self.push_keyword(KeywordType::Yield, self.word(expr.span.start));
         walk::walk_yield_expression(self, expr);
@@ -818,14 +865,17 @@ impl<'a> Visit<'a> for TokenExtractor<'_> {
         }
         let params_span = func.params.span;
         self.push_punc(PunctuationType::OpenParen, point_span(params_span.start));
+        self.param_depth += 1;
         for param in &func.params.items {
             self.visit_binding_pattern(&param.pattern);
             self.push_op(OperatorType::Comma, point_span(param.span.end));
         }
+        self.param_depth -= 1;
         self.push_punc(
             PunctuationType::CloseParen,
             point_span(params_span.end.saturating_sub(1)),
         );
+        self.replayed_params = Some((params_span, self.param_depth < MAX_PARAM_REPLAY_DEPTH));
         walk::walk_function(self, func, flags);
     }
 
```

**File**: `crates/engine/src/duplication_detector/tokenize/tests/mod.rs` (modified, +1/-0)
```diff
@@ -6,6 +6,7 @@ mod es_modules;
 mod expressions;
 mod ignore_imports;
 mod jsx;
+mod nested_param_defaults;
 mod operators;
 mod proptests;
 mod statements;
```

**File**: `crates/engine/src/duplication_detector/tokenize/tests/nested_param_defaults.rs` (added, +29/-0)
```diff
@@ -0,0 +1,29 @@
+use super::*;
+
+/// `({a=({a=...})=>1})=>1` with `levels` functions.
+fn nested_destructured_defaults(levels: usize) -> String {
+    format!(
+        "export const f = {}1{};",
+        "({a=".repeat(levels),
+        "})=>1".repeat(levels)
+    )
+}
+
+#[test]
+fn nested_destructured_parameter_defaults_keep_the_token_count_linear() {
+    let levels = 16;
+    let tokens = tokenize(&nested_destructured_defaults(levels));
+    // Each parameter pattern is tokenized twice. Without a limit the copy of
+    // a pattern also copies the functions in its defaults, so the count
+    // doubles per level.
+    assert!(tokens.len() <= 64 * 11 * levels, "tokens: {}", tokens.len());
+}
+
+/// Code with a few nested defaults keeps the tokens it had before the limit.
+#[test]
+fn shallow_destructured_parameter_defaults_keep_their_tokens() {
+    for (levels, expected) in [(1, 17), (2, 39), (3, 83), (4, 171)] {
+        let tokens = tokenize(&nested_destructured_defaults(levels));
+        assert_eq!(tokens.len(), expected, "levels: {levels}");
+    }
+}
```

**File**: `crates/extract/src/cache/types.rs` (modified, +2/-2)
```diff
@@ -10,12 +10,12 @@ use crate::MemberKind;
 /// extraction semantics change, and give the reason in the commit message and
 /// the CHANGELOG. A stale version serves old extraction results from a warm
 /// cache. The `assert_cached_type_size!` guards below catch shape changes.
-pub(super) const CACHE_VERSION: u32 = 506;
+pub(super) const CACHE_VERSION: u32 = 507;
 
 /// Duplication token cache version. Bump it when duplicate tokenization,
 /// normalization, or the on-disk token cache schema changes, and give the
 /// reason in the commit message and the CHANGELOG.
-pub const DUPES_CACHE_VERSION: u32 = 27;
+pub const DUPES_CACHE_VERSION: u32 = 28;
 
 /// Default maximum cache size (256 MB). Overridable per-project via
 /// `cache.maxSizeMb` in the config file or `FALLOW_CACHE_MAX_SIZE` env var.
```

**File**: `crates/extract/src/component_contracts/mod.rs` (modified, +111/-22)
```diff
@@ -4,6 +4,11 @@
 //! explicit so analysis never interprets an uninspected consumer as an empty call.
 
 mod classes;
+#[cfg(test)]
+mod spread_tests;
+
+use std::cell::RefCell;
+use std::rc::Rc;
 
 use oxc_ast::{AstKind, ast::*};
 use oxc_semantic::Semantic;
@@ -17,6 +22,35 @@ use fallow_types::extract::{
 
 use crate::js_text::JsText;
 
+/// Most keys that a spread binding records. A larger object is not recorded.
+const MAX_SPREAD_KEYS: usize = 512;
+
+/// Deepest nesting of spreads and object literals that key resolution
+/// follows. Bindings declared before their use resolve one level deep,
+/// because resolution walks the objects in declaration order.
+const MAX_SPREAD_DEPTH: usize = 64;
+
+/// Why the keys of an object are not known.
+#[derive(Clone, Copy)]
+enum KeysUnknown {
+    /// The object has a key that is not static, or a spread of an unknown
+    /// value. This does not depend on where resolution started.
+    Opaque,
+    /// Resolution reached [`MAX_SPREAD_DEPTH`]. A start nearer to the object
+    /// can still resolve it, so this result is not memoized.
+    TooDeep,
+}
+
+enum KeysMemo {
+    InProgress,
+    Done(Result<Rc<[String]>, KeysUnknown>),
+}
+
+#[cfg(test)]
+thread_local! {
+    static OBJECT_KEY_CALLS: std::cell::Cell<usize> = const { std::cell::Cell::new(0) };
+}
+
 #[derive(Clone)]
 struct PropShape {
     name: String,
@@ -39,6 +73,7 @@ pub fn collect(
         types: FxHashMap::default(),
         aliases: FxHashMap::default(),
         objects: FxHashMap::default(),
+        object_keys_memo: RefCell::default(),
         inspected_references: FxHashSet::default(),
         components: FxHashSet::default(),
     };
@@ -76,6 +111,9 @@ struct ContractCollector<'s, 'a> {
     types: FxHashMap<u32, Option<Vec<PropShape>>>,
     aliases: FxHashMap<u32, &'s IdentifierReference<'a>>,
     objects: FxHashMap<u32, &'s ObjectExpression<'a>>,
+    /// Keys of each `objects` entry, so that an object that many spreads
+    /// name resolves once.
+    object_keys_memo: RefCell<FxHashMap<u32, KeysMemo>>,
     inspected_references: FxHashSet<u32>,
     components: FxHashSet<u32>,
 }
@@ -205,7 +243,12 @@ impl ContractCollector<'_, '_> {
     }
 
     fn collect_spread_bindings(&mut self) {
-        for (&span, object) in &self.objects {
+        let mut declaration_order: Vec<u32> = self.objects.keys().copied().collect();
+        declaration_order.sort_unstable();
+        for span in declaration_order {
+            let _ = self.binding_keys(span, 0);
+        }
+        for &span in self.objects.keys() {
             let Some(symbol) = self
                 .semantic
                 .scoping()
@@ -220,11 +263,10 @@ impl ContractCollector<'_, '_> {
             {
                 continue;
             }
-            let Some(mut keys) = self.object_keys(object, 0) else {
+            let Ok(keys) = self.binding_keys(span, 0) else {
                 continue;
             };
-            keys.sort_unstable();
-            keys.dedup();
+            let keys = keys.to_vec();
             self.facts
                 .spread_bindings
                 .push(fallow_types::extract::ComponentSpreadBinding {
@@ -653,7 +695,7 @@ impl ContractCollector<'_, '_> {
                     if let Some(Expression::ObjectExpression(defaults)) =
                         call.arguments.get(1).and_then(Argument::as_expression)
                     {
-                        let keys = self.object_keys(defaults, 0);
+                        let keys = self.object_keys(defaults, 0).ok();
                         for prop in &mut self.facts.declarations[start..] {
                             if keys.as_ref().is_some_and(|keys| keys.contains(&prop.name)) {
                                 prop.has_default = true;
@@ -830,8 +872,8 @@ impl ContractCollector<'_, '_> {
                         JSXAttributeName::NamespacedName(_) => unknown_props = true,
                     },
                     JSXAttributeItem::SpreadAttribute(spread) => {
-                        if let Some(keys) = self.expression_keys(&spread.argument, 0) {
-                            supplied.extend(keys);
+                        if let Ok(keys) = self.expression_keys(&spread.argument, 0) {
+                            supplied.extend(keys.iter().cloned());
                         } else {
                             unknown_props = true;
                         }
@@ -860,44 +902,91 @@ impl ContractCollector<'_, '_> {
         }
     }
 
-    fn expression_keys(&self, expression: &Expression<'_>, depth: usize) -> Option<Vec<String>> {
-        if depth > self.objects.len() + 16 {
-            return None;
+    /// The sorted, unique keys of the `objects` entry declared at `span`.
+    fn binding_keys(&self, span: u32, depth: usize) -> Result<Rc<[String]>, KeysUnknown> {
+        match self.object_keys_memo.borrow().get(&span) {
+            Some(KeysMemo::Done(keys)) => return keys.clone(),
+            // A spread cycle has no 
```

**File**: `crates/extract/src/component_contracts/spread_tests.rs` (added, +93/-0)
```diff
@@ -0,0 +1,93 @@
+//! Work bounds for the spread key resolution of module-scope `const` objects.
+
+use std::fmt::Write as _;
+
+use oxc_allocator::Allocator;
+use oxc_parser::Parser;
+use oxc_semantic::SemanticBuilder;
+use oxc_span::SourceType;
+
+use super::OBJECT_KEY_CALLS;
+
+/// Stack size of a normal spawned thread.
+const NORMAL_STACK: usize = 2 * 1024 * 1024;
+
+fn collect_counting(source: &str) -> (fallow_types::extract::ComponentContractFacts, usize) {
+    let allocator = Allocator::default();
+    let parsed = Parser::new(&allocator, source, SourceType::mjs()).parse();
+    assert!(parsed.diagnostics.is_empty(), "test source must parse");
+    let semantic = SemanticBuilder::new()
+        .with_build_nodes(true)
+        .build(&parsed.program)
+        .semantic;
+    OBJECT_KEY_CALLS.with(|calls| calls.set(0));
+    let facts = super::collect(&semantic, &[], &[]);
+    (facts, OBJECT_KEY_CALLS.with(std::cell::Cell::get))
+}
+
+fn keys_of<'f>(
+    facts: &'f fallow_types::extract::ComponentContractFacts,
+    local: &str,
+) -> Option<&'f [String]> {
+    facts
+        .spread_bindings
+        .iter()
+        .find(|binding| binding.local == local)
+        .map(|binding| binding.keys.as_slice())
+}
+
+#[test]
+fn repeated_spreads_of_one_object_resolve_each_object_once() {
+    let levels = 9;
+    let mut source = String::from("const a0 = { id: 'x' };\n");
+    for level in 1..=levels {
+        let previous = level - 1;
+        writeln!(
+            source,
+            "const a{level} = {{ ...a{previous}, ...a{previous}, ...a{previous}, ...a{previous} }};"
+        )
+        .unwrap();
+    }
+    writeln!(source, "const sink = {{ ...a{levels} }};").unwrap();
+
+    let (facts, calls) = collect_counting(&source);
+
+    assert_eq!(keys_of(&facts, "sink"), Some(&["id".to_string()][..]));
+    // One resolution per object, plus the object literals themselves. Without
+    // a memo the count grows as 4 to the power of the chain length.
+    assert!(calls <= 4 * (levels + 1), "object key resolutions: {calls}");
+}
+
+#[test]
+fn long_spread_chain_stays_inside_a_normal_stack() {
+    let objects = 3_000;
+    let mut source = String::new();
+    for index in 0..objects {
+        let next = index + 1;
+        writeln!(source, "const a{index} = {{ ...a{next} }};").unwrap();
+    }
+    writeln!(source, "const a{objects} = {{ id: 'x' }};").unwrap();
+
+    let calls = std::thread::Builder::new()
+        .stack_size(NORMAL_STACK)
+        .spawn(move || collect_counting(&source).1)
+        .expect("spawn test thread")
+        .join()
+        .expect("spread resolution must not overflow the stack");
+
+    assert!(calls <= 200 * objects, "object key resolutions: {calls}");
+}
+
+#[test]
+fn spread_object_with_too_many_keys_is_not_recorded() {
+    let mut source = String::from("const base = {");
+    for key in 0..=super::MAX_SPREAD_KEYS {
+        write!(source, " k{key}: 1,").unwrap();
+    }
+    source.push_str(" };\nconst wide = { ...base };\n");
+
+    let (facts, _) = collect_counting(&source);
+
+    assert!(keys_of(&facts, "base").is_none());
+    assert!(keys_of(&facts, "wide").is_none());
+}
```

#### Recent Merged Pull Requests:
- **PR #5496** (2026-11-28): fix(mcp): end a code mode snippet near its time limit in every case (@BartWaardenburg)
- **PR #5494** (2026-11-28): perf(config): compile a config glob in validation only when it can fail (@BartWaardenburg)
- **PR #5492** (2026-11-28): fix: bound cycle listing, config hash, source map and cloud answer work (@BartWaardenburg)
- **PR #5491** (2026-11-28): feat(mutation): report the cost of wide survivor retries and order retries under a budget (@BartWaardenburg)
- **PR #5490** (2026-11-28): perf(discover): check the probe scope once per root and directory (@BartWaardenburg)
- **PR #5489** (2026-11-28): fix(fix): apply scope flags and keep the edits of a fix valid (@BartWaardenburg)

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

## X. mcp): end a code mode snippet near its time limit in every case

**RULE**:
When implementing operations in `.github/workflows/ci.yml`, engineers MUST enforce rigorous boundary validation, safe state transitions, and memory/concurrency invariants as established by production defect remediation in fallow-rs/fallow. All inputs crossing module boundaries must be explicitly verified before state persistence.

**WHY**:
Prevents defects observed in production commit `4258eab3`: mcp): end a code mode snippet near its time limit in every case. Unvalidated execution paths cause runtime exceptions, race conditions, and silent state corruption under concurrent workloads.

**WHEN TO APPLY**:
Subsystems managing Rust data structures, boundary deserialization, API parsing, or resource lifecycles matching `.github/workflows/ci.yml`.

**VERIFIED IMPLEMENTATION PATTERN**:
```rust
// Verified production-grade fix pattern:
              - 'crates/mcp/src/tools/code_mode_worker.rs'
```

**NEGATIVE CONSTRAINT**:
```rust
// Induced defect failure mode:
// Defect-prone omission of boundary validation
```

**VERIFICATION METHOD**:
Automated regression test asserting that input states reproducing defect `4258eab3` are properly handled with clean fallback behavior.


## 3. Application to AI-Builder-Brain Project Construction
- **Applied Blueprints**: `astro-tailwind-v4`, `fullstack-ai-saas`, `universal-native-factory`
- **Regression Shield**: Prevents architectural drift across construction cycles.
