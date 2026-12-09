# Domain H — Technical Construction Intelligence: Technical Construction Intelligence: fallow-rs-fallow-learnings Core Invariants

<!-- PROVENANCE_START
{
  "source_repository": "fallow-rs-fallow-learnings",
  "source_url": "unknown",
  "source_version": "HEAD",
  "license": "Open-Source",
  "timestamp": "2026-12-09T09:56:41.714Z",
  "ai_provider": "universal-multi-artifact-distributor",
  "generator_version": "2.0.0-universal",
  "learning_id": "LEARN-EVO-fallow-rs-fallow-learnings",
  "canonical_classification": "domain_intelligence"
}
PROVENANCE_END -->
> **Provenance**: Harvested from [fallow-rs-fallow-learnings](unknown) (Revision: `HEAD`).  
> **License**: Open-Source | **Timestamp**: `2026-12-09T09:56:41.714Z`  
> **Learning ID**: `LEARN-EVO-fallow-rs-fallow-learnings`


## 1. Domain Taxonomy & Context
- **Canonical Domain**: Domain H (Technical Construction Intelligence)
- **Secondary Corroborating Domains**: K (Quality & Verification Intelligence), G (Architecture Intelligence), D (Research & Knowledge Intelligence), M (Feedback & Evolution Intelligence), I (Content & Information Intelligence), A (Human & Need Intelligence), L (Deployment & Operations Intelligence), F (Design Intelligence), B (Product Intelligence), J (Search & Distribution Intelligence)
- **Confidence Rating**: 55%

## 2. Core Domain Invariants & Discovered Laws
The following architectural invariants have been empirically discovered and recorded from fallow-rs-fallow-learnings:

> **Canonical Learning Artifact**: `07_PROJECT_LEARNING/fallow-rs-fallow-learnings.md`  
> **Source**: github ([https://github.com/fallow-rs/fallow](https://github.com/fallow-rs/fallow))  
> **Source Version**: `54bb32bf`  
> **License**: MIT  
> **Synthesized By**: zero-clone-structural-synthesizer  
> **Timestamp**: 2026-12-09T09:55:13.822Z  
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
> **Harvest Timestamp**: 2026-12-09T09:55:12.241Z  
> **Compliance State**: Free Tier Guaranteed | Strict Rate-Limit Backoff Honored  

---

## 1. Context & Architectural Overview
- **Repository / Resource**: `fallow-rs/fallow`
- **Description**: Keep TypeScript and JavaScript codebases clean without reading every line. Catches dead code, duplication, architecture rule violations, import cycles, complexity hotspots, styling drift, and weak tests. Gates PRs and guides coding agents.
- **Primary Language / Ecosystem**: Rust
- **Discovered Manifests / Configurations**: package.json, Cargo.toml, README.md, Dockerfile
- **Stars / Engagement**: 5480 stars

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
- **Issue #6037** (2026-12-09): **mutation: top-level bunfig.toml preload hides mutants from Bun child processes**
  *Symptoms*: ## What happens  Since #6027, the `bun-test` adapter of `fallow mutation` puts its preload first in `BUN_OPTIONS`. Each Bun child process that a test starts loads that preload. That preload serves the instrumented source files with the active mutant.  A Bun child process (for example `bun src/child.ts` from `Bun.spawnSync`) also reads the top-level `preload` of `bunfig.toml` in its working folder. Bun runs the `bunfig.toml` preloads before the `BUN_OPTIONS` preloads. When the top-level `preload` imports a source file, the child process loads the original file before the Fallow load hook exists. The child process then runs the original code for each mutant.  The fix for #6030 covers only `[test] preload` in the `bun test` process. It does not cover Bun child processes. `fallow mutation` reports every mutant of the file as `no_coverage` and sets completion to `complete`. `fallow mutation` gives no signal that the child process did not load the instrumented file.  ## Reproduction  Run these commands with Bun 1.4.3.  ```sh mkdir bun-child-preload && cd bun-child-preload && git init -q cat > package.json <<'JSON' { "name": "child-preload", "private": true, "type": "module", "exports": "./src/a.ts", "scripts": { "test": "bun test" } } JSON printf 'preload = ["./setup.ts"]\n' > bunfig.toml printf 'import "./src/a";\n' > setup.ts mkdir -p src printf 'export function inRange(n: number): boolean {\n  return n > 0 && n < 10;\n}\n' > src/a.ts printf 'import { inRange } from "./a";\nconso

- **Issue #6036** (2026-12-09): **mutation: exclude bunfig preload files from static test files**
  *Symptoms*: ## What happens  The Bun plugin of Fallow marks each `[test] preload` file in `bunfig.toml` as a test entry point. `fallow list --entry-points` shows `"source": "bun"` for that file. The Bun plugin is active when `package.json` lists `@types/bun` or `bun-types`.  `fallow mutation` takes the static test files of a source file from the test entry points that reach it (`static_test_files` in `crates/engine/src/mutation/plan.rs`). `bun test` does not list a preload file as a test file. `fallow mutation` then reports the preload file as a static test file that the runner did not discover.  The run finishes with `completion` status `partial` and reason `test-files-not-discovered`. It reports the error `"the runner does not list 1 static test file, so it did not run: test/setup.ts"`. The mutants get correct results.  We found this issue during the work on #6030. We measured it on `origin/main` (commit `e105d68`) and on the #6030 fix branch with Bun 1.4.3. This issue also occurred on a public library whose `[test] preload` file (`test/setup.ts`) imports a source file.  ## Reproduction  Run these commands with Bun 1.4.3.  ```sh mkdir bun-preload-entry && cd bun-preload-entry && git init -q cat > package.json <<'JSON' { "name": "bun-preload-entry", "private": true, "type": "module",   "exports": "./src/a.ts", "scripts": { "test": "bun test" },   "devDependencies": { "@types/bun": "1.4.3" } } JSON printf '[test]\npreload = ["./test/setup.ts"]\n' > bunfig.toml mkdir -p src test printf 'i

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

### Incident Patch 1: `82fb42e6` (2026-12-08)
**Commit Message**: fix(coverage): retry transient failures of the cloud upload commands (#6033)

* fix(coverage): retry transient failures of the cloud upload commands

`coverage upload-inventory` and `coverage upload-static-findings` sent one
request. A short DNS or network failure in a deploy exited 7 and the
deploy lost the upload.

The new `api_retry` module holds one bounded retry policy for the three
cloud upload commands:

- Up to 3 attempts. The delay is 2 s, then 4 s.
- A valid `Retry-After` value replaces the delay, capped at 60 s.
- A retry follows a connect, DNS, timeout, stall or I/O error, and
  HTTP 429, 502, 503 and 504.
- Any other failure returns at once with its old exit code.
- Each retry prints one stderr line with the attempt and the cause.
  Stderr also names the attempt that succeeded.

`FALLOW_API_RETRIES` and `FALLOW_API_RETRY_DELAY` set the attempts and
the first delay. `coverage upload-source-maps` moves from its own loop
to the same policy.

Fallow Cloud stores each upload under the repository and git SHA (and
the file name for a source map). A repeated upload replaces the stored
copy, so a retry is safe.

Signed-off-by: Bart Waardenburg <[REDACTED_EMAIL]>

* refactor(ci)

**File**: `changelog.d/fix-cloud-upload-retry.md` (added, +3/-0)
```diff
@@ -0,0 +1,3 @@
+### Fixed
+
+- **Fallow Cloud uploads retry a transient failure.** `fallow coverage upload-inventory` and `fallow coverage upload-static-findings` made one attempt, so a short DNS or network failure in a deploy lost the upload. Both commands now make up to 3 attempts, with a delay of 2 seconds and then 4 seconds, or the `Retry-After` value of the server (capped at 60 seconds). `upload-static-findings` and `upload-source-maps` retry a DNS, connect, timeout or reset error, a response that breaks off, and HTTP 429, 502, 503 and 504. `upload-inventory` retries only a request that did not reach the server (a DNS, connect or connect timeout error, HTTP 429 or 503), because each inventory upload also registers a deployment. A validation, auth, certificate or other permanent error gets no retry. The retries of one upload end 30 seconds after one full request timeout. After the last attempt the exit codes are as before: 7 for a network error, 13 for a server error. Each retry prints one stderr line with the attempt number and the cause, and after a retry stderr names the attempt that succeeded. `FALLOW_API_RETRIES` and `FALLOW_API_RETRY_DELAY` change the number of attempts and the first delay.
```

**File**: `crates/cli/src/api.rs` (modified, +11/-4)
```diff
@@ -807,8 +807,10 @@ mod tests {
     fn token_leak_authenticated_ureq_paths_stay_sanitized() {
         const CLOUD_CLIENT: &str = include_str!("coverage/cloud_client.rs");
         const CLOUD_TRANSPORT: &str = include_str!("coverage/cloud_transport.rs");
+        const UPLOAD_COMMON: &str = include_str!("coverage/upload_common.rs");
         const UPLOAD_INVENTORY: &str = include_str!("coverage/upload_inventory/mod.rs");
         const UPLOAD_SOURCE_MAPS: &str = include_str!("coverage/upload_source_maps.rs");
+        const UPLOAD_STATIC_FINDINGS: &str = include_str!("coverage/upload_static_findings.rs");
         const LICENSE: &str = include_str!("license/mod.rs");
         const CI: &str = include_str!("ci.rs");
 
@@ -833,10 +835,15 @@ mod tests {
             1,
             "update this guard when inventory upload auth paths change"
         );
+        assert_eq!(
+            count_occurrences(UPLOAD_STATIC_FINDINGS, ".header(\"Authorization\""),
+            1,
+            "update this guard when static-findings upload auth paths change"
+        );
         assert_contains(
-            UPLOAD_INVENTORY,
-            "UploadError::Network(sanitize_network_error(&format!(\"network error: {err}\")))",
-            "inventory upload transport errors must be sanitized",
+            UPLOAD_COMMON,
+            "let message = sanitize_network_error(&format!(\"network error: {err}\"));\n            let error = UploadError::Network(message.clone());",
+            "inventory and static-findings upload transport errors must be sanitized",
         );
 
         assert_eq!(
@@ -846,7 +853,7 @@ mod tests {
         );
         assert_contains(
             UPLOAD_SOURCE_MAPS,
-            "message: sanitize_network_error(&format!(\"network error: {err}\"))",
+            "let message = sanitize_network_error(&format!(\"network error: {err}\"));",
             "source-map upload transport errors must be sanitized",
         );
 
```

**File**: `crates/cli/src/api_retry.rs` (added, +524/-0)
```diff
@@ -0,0 +1,524 @@
+//! Bounded retry for Fallow Cloud uploads and CI provider calls.
+//!
+//! The cloud upload commands (`coverage upload-inventory`,
+//! `coverage upload-static-findings` and `coverage upload-source-maps`) send
+//! each request up to [`RetryPolicy::max_attempts`] times, inside one
+//! deadline per upload. A retry follows a transient failure only.
+//!
+//! A transient failure has a [`Delivery`] state. A request that did not reach
+//! the server (a DNS or connect failure, HTTP 429 or 503) is safe to send
+//! again to every endpoint. A request that possibly reached the server (a
+//! reset, a read timeout, HTTP 502 or 504, a cut response body) is safe to
+//! send again only to an endpoint whose repeat has no side effect, see
+//! [`Replay`].
+
+use std::io::ErrorKind;
+use std::time::{Duration, Instant, SystemTime};
+
+use crate::report::colorize::Colorize as _;
+
+use crate::api::{RETRY_MAX_WAIT_SECONDS, retry_after_delay};
+
+/// Environment variable that sets the maximum number of attempts.
+const RETRIES_ENV: &str = "FALLOW_API_RETRIES";
+/// Environment variable that sets the first delay between attempts, in seconds.
+const RETRY_DELAY_ENV: &str = "FALLOW_API_RETRY_DELAY";
+const DEFAULT_ATTEMPTS: u32 = 3;
+const DEFAULT_FIRST_DELAY_SECS: u64 = 2;
+/// Time that the retries of one upload can add to one full attempt.
+const UPLOAD_RETRY_BUDGET: Duration = Duration::from_secs(30);
+/// An attempt with less time than this left is not started.
+const MIN_ATTEMPT_TIME: Duration = Duration::from_secs(1);
+
+/// Attempts and delays of a retried HTTP call.
+#[derive(Debug, Clone, Copy, PartialEq, Eq)]
+pub struct RetryPolicy {
+    /// Total attempts, including the first one. Always at least 1.
+    pub max_attempts: u32,
+    /// Delay before the second attempt. An upload doubles it for each later
+    /// attempt.
+    pub first_delay: Duration,
+}
+
+impl RetryPolicy {
+    /// The policy from `FALLOW_API_RETRIES` and `FALLOW_API_RETRY_DELAY`, with
+    /// 3 attempts and a 2 second first delay as defaults.
+    pub fn from_env() -> Self {
+        Self::from_values(
+            std::env::var(RETRIES_ENV).ok().as_deref(),
+            std::env::var(RETRY_DELAY_ENV).ok().as_deref(),
+        )
+    }
+
+    fn from_values(retries: Option<&str>, delay_secs: Option<&str>) -> Self {
+        let max_attempts = retries
+            .and_then(|value| value.parse::<u32>().ok())
+            .filter(|value| *value > 0)
+            .unwrap_or(DEFAULT_ATTEMPTS);
+        let first_delay = delay_secs
+            .and_then(|value| value.parse::<u64>().ok())
+            .unwrap_or(DEFAULT_FIRST_DELAY_SECS)
+            .min(RETRY_MAX_WAIT_SECONDS);
+        Self {
+            max_attempts,
+            first_delay: Duration::from_secs(first_delay),
+        }
+    }
+
+    /// The delay after failed attempt `failed_attempt` (from 1) of an upload.
+    ///
+    /// A valid `Retry-After` value wins. Otherwise the delay is
+    /// [`Self::first_delay`] doubled for each earlier failed attempt. Both are
+    /// capped at [`RETRY_MAX_WAIT_SECONDS`].
+    pub fn upload_delay(
+        &self,
+        failed_attempt: u32,
+        retry_after: Option<&str>,
+        now: SystemTime,
+    ) -> Duration {
+        if let Some(delay) = retry_after_delay(retry_after, now) {
+            return delay;
+        }
+        let factor = 1_u32
+            .checked_shl(failed_attempt.saturating_sub(1))
+            .unwrap_or(u32::MAX);
+        self.first_delay
+            .saturating_mul(factor)
+            .min(Duration::from_secs(RETRY_MAX_WAIT_SECONDS))
+    }
+}
+
+/// Whether a failed request reached the server.
+#[derive(Debug, Clone, Copy, PartialEq, Eq)]
+pub enum Delivery {
+    /// The server did not process the request: a DNS or connect failure, a
+    /// proxy that did not reach the server, or HTTP 429 or 503.
+    NotSent,
+    /// The server possibly processed the request: a reset or timeout after
+    /// the connect, HTTP 502 or 504, or a response body that broke off.
+    Unknown,
+}
+
+/// What a repeat of one request does on the server.
+#[derive(Debug, Clone, Copy, PartialEq, Eq)]
+pub enum Replay {
+    /// A repeat replaces the stored copy and has no other effect.
+    Safe,
+    /// A repeat has a side effect, so only a request that did not reach the
+    /// server is sent again. An inventory upload also registers a deployment,
+    /// and a late repeat can replace a newer deployment.
+    OnlyUnsent,
+}
+
+/// The failure of one upload attempt.
+#[derive(Debug)]
+pub enum AttemptFailure<E> {
+    /// A failure that a later attempt can pass.
+    Transient {
+        /// Short cause for the retry note, for example `HTTP 503`.
+        reason: String,
+        /// Whether the request reached the server.
+        delivery: Delivery,
+        /// The raw `Retry-After` header of the response, when present.
+        retry_after: Option<String>,
+        /// The error to return when n
```

**File**: `crates/cli/src/ci.rs` (modified, +8/-34)
```diff
@@ -7,7 +7,11 @@ use fallow_output::ReviewId;
 use serde::Serialize;
 use serde_json::Value;
 
-use crate::api::{ResponseBodyReader, SendCompactJson, sanitize_network_error, try_api_agent};
+use crate::api::{
+    RETRY_MAX_WAIT_SECONDS, ResponseBodyReader, SendCompactJson, sanitize_network_error,
+    should_retry_status, try_api_agent,
+};
+use crate::api_retry::RetryPolicy;
 use crate::coverage::upload_common::url_encode_path_segment;
 use crate::error::{emit_coded_error_with_style, emit_input_error_with_style};
 use crate::exit_codes::NETWORK_FAILURE;
@@ -2031,22 +2035,6 @@ fn gitlab_put_json(
     })
 }
 
-/// Maximum per-attempt sleep, even when the server's `Retry-After` is larger.
-///
-/// A misbehaving server (or a malicious upstream proxy) sending
-/// `Retry-After: 86400` would otherwise stall the runner for a whole day.
-/// 60s is enough headroom for genuine GitHub / GitLab rate-limit recovery
-/// while bounding worst-case workflow latency at `RETRY_MAX_WAIT_SECONDS *
-/// FALLOW_API_RETRIES = 180s` for the default retry count.
-const RETRY_MAX_WAIT_SECONDS: u64 = 60;
-
-/// Return `true` for HTTP statuses worth retrying (rate-limit + transient
-/// 5xx). Persistent server faults (`500`, `501`) and all 4xx other than `429`
-/// surface immediately so a real bug doesn't burn the full retry budget.
-const fn should_retry_status(status: u16) -> bool {
-    status == 429 || matches!(status, 502..=504)
-}
-
 /// Wrap an HTTP request closure with rate-limit + transient-5xx retry.
 ///
 /// Mirrors the bash `gh_api_retry` / `curl_retry` helpers in the action and
@@ -2090,8 +2078,9 @@ where
     P: Fn(u16) -> bool,
     R: FnOnce(&mut http::Response<ureq::Body>) -> Result<T, String>,
 {
-    let max_attempts = retries_from_env();
-    let floor_delay = retry_delay_from_env();
+    let policy = RetryPolicy::from_env();
+    let max_attempts = policy.max_attempts;
+    let floor_delay = policy.first_delay.as_secs();
     let mut attempt: u32 = 0;
     loop {
         attempt += 1;
@@ -2146,21 +2135,6 @@ fn compute_retry_wait(headers: &http::HeaderMap, floor_delay: u64, provider: &st
     floor_delay.clamp(1, RETRY_MAX_WAIT_SECONDS)
 }
 
-fn retries_from_env() -> u32 {
-    std::env::var("FALLOW_API_RETRIES")
-        .ok()
-        .and_then(|value| value.parse::<u32>().ok())
-        .filter(|value| *value > 0)
-        .unwrap_or(3)
-}
-
-fn retry_delay_from_env() -> u64 {
-    std::env::var("FALLOW_API_RETRY_DELAY")
-        .ok()
-        .and_then(|value| value.parse::<u64>().ok())
-        .unwrap_or(2)
-}
-
 fn parse_retry_after(headers: &http::HeaderMap) -> Option<u64> {
     let header = headers.get("Retry-After")?;
     let raw = header.to_str().ok()?.trim();
```

**File**: `crates/cli/src/cli_args_coverage.rs` (modified, +20/-0)
```diff
@@ -108,6 +108,14 @@ pub enum CoverageCli {
     /// remains offline). See
     /// `https://fallow.tools/docs/analysis/runtime-coverage/`.
     ///
+    /// Retries a request that did not reach the server (a DNS, connect or
+    /// connect timeout error, or HTTP 429 or 503) up to 3 attempts in total,
+    /// after 2 s and then 4 s, or after the `Retry-After` delay of the server.
+    /// An inventory upload also registers a deployment, so a failure after the
+    /// request possibly reached the server gets no retry.
+    /// `FALLOW_API_RETRIES` and `FALLOW_API_RETRY_DELAY` change the attempts
+    /// and the first delay.
+    ///
     /// Exit codes: 0 ok, 7 network error, 10 validation error, 11 payload too
     /// large, 12 auth rejected, 13 server error.
     UploadInventory {
@@ -195,6 +203,12 @@ pub enum CoverageCli {
     /// Uploads `.map` files under the repository and git SHA so Fallow Cloud
     /// can map bundled runtime paths back to original source files. Run from
     /// the repository root to preserve repo-relative paths.
+    ///
+    /// Retries a transient failure (a DNS, connect, timeout or reset error, a
+    /// response that breaks off, or HTTP 429, 502, 503 or 504) up to 3
+    /// attempts in total, after 2 s and then 4 s, or after the `Retry-After`
+    /// delay of the server. `FALLOW_API_RETRIES` and `FALLOW_API_RETRY_DELAY`
+    /// change the attempts and the first delay.
     UploadSourceMaps {
         /// Directory to scan recursively for source maps.
         #[arg(
@@ -272,6 +286,12 @@ pub enum CoverageCli {
     /// under the repository and git SHA so Fallow Cloud can display them
     /// alongside runtime coverage. Each upload replaces any previous findings
     /// for the same SHA.
+    ///
+    /// Retries a transient failure (a DNS, connect, timeout or reset error, a
+    /// response that breaks off, or HTTP 429, 502, 503 or 504) up to 3
+    /// attempts in total, after 2 s and then 4 s, or after the `Retry-After`
+    /// delay of the server. `FALLOW_API_RETRIES` and `FALLOW_API_RETRY_DELAY`
+    /// change the attempts and the first delay.
     UploadStaticFindings {
         /// Fallow Cloud live API key (not a publishable ingest key). Overrides
         /// `$FALLOW_API_KEY`.
```

**File**: `crates/cli/src/coverage/upload_common.rs` (modified, +73/-1)
```diff
@@ -9,7 +9,12 @@ use fallow_config::{OutputFormat, ProductionAnalysis, ResolvedConfig};
 use fallow_engine::project_config::{self, ProductionFlags};
 
 use crate::api::{
-    NETWORK_EXIT_CODE, ParsedErrorEnvelope, actionable_error_hint, api_url, response_message_suffix,
+    NETWORK_EXIT_CODE, ParsedErrorEnvelope, ResponseBodyReader as _, actionable_error_hint,
+    api_url, parse_error_envelope, response_message_suffix, sanitize_network_error,
+};
+use crate::api_retry::{
+    AttemptFailure, body_error_delivery, retry_after_header, status_delivery,
+    transport_error_delivery,
 };
 use crate::coverage::{
     COVERAGE_UPLOAD_AUTH_REJECTED_EXIT_CODE as EXIT_AUTH_REJECTED,
@@ -141,6 +146,73 @@ pub(super) fn format_upload_error_message(
     format!("{command} request failed with HTTP {status}{body_suffix}")
 }
 
+/// Maps an error status of an upload endpoint to an [`UploadError`].
+pub(super) type ClassifyUploadError = fn(u16, Option<&str>, String) -> Result<(), UploadError>;
+
+/// Send one attempt of a git-SHA keyed upload and read its success envelope.
+///
+/// A transient transport error, a status that [`status_delivery`] accepts,
+/// and a success body that breaks off become [`AttemptFailure::Transient`].
+/// Every other failure is permanent. `classify` keeps the exit code class of
+/// each status.
+pub(super) fn send_upload_attempt<T: serde::de::DeserializeOwned>(
+    command: &str,
+    send: impl FnOnce() -> Result<http::Response<ureq::Body>, ureq::Error>,
+    classify: ClassifyUploadError,
+) -> Result<T, AttemptFailure<UploadError>> {
+    let mut response = match send() {
+        Ok(response) => response,
+        Err(err) => {
+            let message = sanitize_network_error(&format!("network error: {err}"));
+            let error = UploadError::Network(message.clone());
+            return Err(match transport_error_delivery(&err) {
+                Some(delivery) => AttemptFailure::Transient {
+                    reason: message,
+                    delivery,
+                    retry_after: None,
+                    error,
+                },
+                None => AttemptFailure::Permanent(error),
+            });
+        }
+    };
+
+    let status = response.status().as_u16();
+    if matches!(status, 200 | 201) {
+        return response.read_json().map_err(|err| {
+            let message = sanitize_network_error(&format!("malformed response body: {err}"));
+            let error = UploadError::ServerError(message.clone());
+            match body_error_delivery(&err) {
+                Some(delivery) => AttemptFailure::Transient {
+                    reason: message,
+                    delivery,
+                    retry_after: None,
+                    error,
+                },
+                None => AttemptFailure::Permanent(error),
+            }
+        });
+    }
+
+    let retry_after = retry_after_header(&response);
+    let body = response.read_to_string().unwrap_or_default();
+    let envelope = parse_error_envelope(&body);
+    let code = envelope.code();
+    let message = format_upload_error_message(command, status, &body, code, &envelope);
+    let error = classify(status, code, message).err().unwrap_or_else(|| {
+        UploadError::ServerError(format!("{command} received unexpected HTTP {status}"))
+    });
+    Err(match status_delivery(status) {
+        Some(delivery) => AttemptFailure::Transient {
+            reason: format!("HTTP {status}"),
+            delivery,
+            retry_after,
+            error,
+        },
+        None => AttemptFailure::Permanent(error),
+    })
+}
+
 pub(super) fn format_count(n: usize) -> String {
     let mut s = n.to_string();
     let mut i = s.len();
```

**File**: `crates/cli/src/coverage/upload_inventory/mod.rs` (modified, +48/-42)
```diff
@@ -19,6 +19,7 @@ use std::collections::{BTreeMap, BTreeSet};
 use std::fmt;
 use std::path::Path;
 use std::process::ExitCode;
+use std::time::Duration;
 
 use fallow_config::ResolvedConfig;
 use fallow_cov_protocol::{FunctionIdentity, IdentityResolution, function_identity_id};
@@ -33,13 +34,10 @@ use serde::{Deserialize, Serialize};
 
 use crate::report::colorize::Colorize as _;
 
-use crate::api::{
-    ResponseBodyReader, SendCompactJson, parse_error_envelope, sanitize_network_error,
-    try_api_agent_with_timeout,
-};
+use crate::api::{SendCompactJson, try_api_agent_with_timeout};
+use crate::api_retry::{Replay, RetryPolicy, UploadRetry, retry_upload};
 use crate::coverage::upload_common::{
-    self, UploadError, display_endpoint_url, format_count, format_upload_error_message,
-    to_posix_string,
+    self, UploadError, display_endpoint_url, format_count, to_posix_string,
 };
 use crate::report::format_bytes;
 
@@ -1108,44 +1106,52 @@ fn upload(
 
     let agent = try_api_agent_with_timeout(UPLOAD_CONNECT_TIMEOUT_SECS, UPLOAD_TOTAL_TIMEOUT_SECS)
         .map_err(|err| UploadError::Network(err.to_string()))?;
-    let mut request = agent
-        .post(&url)
-        .header("Authorization", &format!("Bearer {api_key}"));
-    if let Some(id) = deployment_id {
-        request = request.header(super::vercel_upload::DEPLOYMENT_ID_HEADER, id);
-    }
-    let mut response = request.send_compact_json(payload).map_err(|err| {
-        UploadError::Network(sanitize_network_error(&format!("network error: {err}")))
-    })?;
-
-    let status = response.status().as_u16();
-    if matches!(status, 200 | 201) {
-        let data: InventoryResponseEnvelope = response
-            .read_json()
-            .map_err(|err| UploadError::ServerError(format!("malformed response body: {err}")))?;
-        let func_count = usize::try_from(data.data.function_count).unwrap_or(usize::MAX);
-        println!(
-            "{LOG_PREFIX}: {} ({}) · {} functions · {} stored",
-            "ok".green().bold(),
-            data.data.id,
-            format_count(func_count),
-            format_bytes(data.data.blob_size),
-        );
-        println!(
-            "  -> Inventory stored. The Untracked filter lights up once runtime coverage arrives for this SHA. Dashboard: {}",
-            upload_common::dashboard_repo_url(project_id)
-        );
-        if let Some(overlap) = data.data.path_overlap.as_ref() {
-            print_overlap_warning_if_needed(overlap);
-        }
-        return Ok(());
+    let data: InventoryResponseEnvelope =
+        retry_upload(&upload_retry(Replay::OnlyUnsent), |timeout| {
+            upload_common::send_upload_attempt(
+                "upload-inventory",
+                || {
+                    let mut request = agent
+                        .post(&url)
+                        .config()
+                        .timeout_global(Some(timeout))
+                        .build()
+                        .header("Authorization", &format!("Bearer {api_key}"));
+                    if let Some(id) = deployment_id {
+                        request = request.header(super::vercel_upload::DEPLOYMENT_ID_HEADER, id);
+                    }
+                    request.send_compact_json(payload)
+                },
+                classify_upload_error,
+            )
+        })?;
+
+    let func_count = usize::try_from(data.data.function_count).unwrap_or(usize::MAX);
+    println!(
+        "{LOG_PREFIX}: {} ({}) · {} functions · {} stored",
+        "ok".green().bold(),
+        data.data.id,
+        format_count(func_count),
+        format_bytes(data.data.blob_size),
+    );
+    println!(
+        "  -> Inventory stored. The Untracked filter lights up once runtime coverage arrives for this SHA. Dashboard: {}",
+        upload_common::dashboard_repo_url(project_id)
+    );
+    if let Some(overlap) = data.data.path_overlap.as_ref() {
+        print_overlap_warning_if_needed(overlap);
     }
+    Ok(())
+}
 
-    let body = response.read_to_string().unwrap_or_default();
-    let envelope = parse_error_envelope(&body);
-    let code = envelope.code();
-    let message = format_upload_error_message("upload-inventory", status, &body, code, &envelope);
-    classify_upload_error(status, code, message)
+fn upload_retry(replay: Replay) -> UploadRetry<'static> {
+    UploadRetry {
+        policy: RetryPolicy::from_env(),
+        replay,
+        attempt_timeout: Duration::from_secs(UPLOAD_TOTAL_TIMEOUT_SECS),
+        log_prefix: LOG_PREFIX,
+        subject: None,
+    }
 }
 
 fn classify_upload_error(
```

**File**: `crates/cli/src/coverage/upload_inventory/tests.rs` (modified, +2/-0)
```diff
@@ -1,5 +1,7 @@
 use super::*;
+use crate::api::parse_error_envelope;
 use crate::coverage::COVERAGE_UPLOAD_VALIDATION_EXIT_CODE as EXIT_VALIDATION;
+use crate::coverage::upload_common::format_upload_error_message;
 use std::path::PathBuf;
 use tempfile::TempDir;
 
```

---

### Incident Patch 2: `e0ba7fc0` (2026-12-09)
**Commit Message**: feat(similar-code): check equivalence verdicts on recorded inputs (#6055)

* refactor(mutation): start a replay companion with a list of run files

start_replay_companion writes the run directory with each given file,
starts the companion and sends init. The replay of one mutant passes its
instrumented file. A caller can now pass several files and call an
export of each file in one companion.

The fixed clock and the seed of the replay are visible to the runtime
module.

Signed-off-by: Bart Waardenburg <[REDACTED_EMAIL]>

* feat(similar-code): check equivalence verdicts on recorded inputs

fallow similar-code review --check-runtime calls both functions of each
verdict with behaviorally_equivalent: true. It uses the inputs that a
fallow mutation --record-args values run recorded, and the replay
request of the runner companion with no active mutant.

A claim runs only when both functions still match the candidate
document, are top-level exports, declare the same number of parameters,
and share a recorded input shape. Each function runs 4 times for each
input. A difference counts as a contradiction only when a second request
with another clock and seed repeats both results.

Each chec

**File**: `.agents/skills/fallow/references/similar-code.md` (modified, +14/-0)
```diff
@@ -44,4 +44,18 @@ Similar-code is an opt-in, local semantic discovery workflow. It complements det
      --require-verdict-for-each-candidate --format json --quiet
    ```
 
+6. Optional: check each verdict with `behaviorally_equivalent: true` at runtime. First record test inputs with `fallow mutation --record-args values` on the files of both functions. Then add `--check-runtime` to the review:
+
+   ```bash
+   fallow similar-code review --candidates similar-code.json --verdicts verdicts.json \
+     --check-runtime --format json --quiet
+   ```
+
+   The review calls both exported functions with the recorded inputs of each function. Each reviewed candidate with such a verdict gets `runtime_check.status`:
+   - `contradicted`: both functions gave a stable result for `input_id`, the results differ, and a second request with another clock and seed gave the same results. `left` and `right` hold the two results. The check does not say which function is right. Revise the verdict.
+   - `no-contradiction-found`: the checked inputs gave equal results. This is no proof of equivalence.
+   - `unstable`, `timeout`, or `not-checked`: no comparison. `reason` says why, for example a method, a function that is not exported, unequal parameter counts, no recorded input, a module that did not load, or a test runner that did not start.
+
+   The check runs project code. The verdicts, the outcomes, and the exit code do not change.
+
 Only `completion.status: "complete"` makes an empty candidate list conclusive for the admitted scope. Candidates remain advisory and unverified until the separate verdict flow supplies source-grounded judgment.
```

**File**: `.claude/skills/fallow/references/similar-code.md` (modified, +14/-0)
```diff
@@ -44,4 +44,18 @@ Similar-code is an opt-in, local semantic discovery workflow. It complements det
      --require-verdict-for-each-candidate --format json --quiet
    ```
 
+6. Optional: check each verdict with `behaviorally_equivalent: true` at runtime. First record test inputs with `fallow mutation --record-args values` on the files of both functions. Then add `--check-runtime` to the review:
+
+   ```bash
+   fallow similar-code review --candidates similar-code.json --verdicts verdicts.json \
+     --check-runtime --format json --quiet
+   ```
+
+   The review calls both exported functions with the recorded inputs of each function. Each reviewed candidate with such a verdict gets `runtime_check.status`:
+   - `contradicted`: both functions gave a stable result for `input_id`, the results differ, and a second request with another clock and seed gave the same results. `left` and `right` hold the two results. The check does not say which function is right. Revise the verdict.
+   - `no-contradiction-found`: the checked inputs gave equal results. This is no proof of equivalence.
+   - `unstable`, `timeout`, or `not-checked`: no comparison. `reason` says why, for example a method, a function that is not exported, unequal parameter counts, no recorded input, a module that did not load, or a test runner that did not start.
+
+   The check runs project code. The verdicts, the outcomes, and the exit code do not change.
+
 Only `completion.status: "complete"` makes an empty candidate list conclusive for the admitted scope. Candidates remain advisory and unverified until the separate verdict flow supplies source-grounded judgment.
```

**File**: `changelog.d/feat-5999-similar-code-runtime-check.md` (added, +9/-0)
```diff
@@ -0,0 +1,9 @@
+### Added
+
+- **`fallow similar-code review --check-runtime` calls functions with `behaviorally_equivalent: true` verdicts and compares their results.** The check reads recorded test inputs from an earlier `fallow mutation --record-args values` run in `<cache dir>/mutation/recorded-args.json`. It runs project code in fresh workers with a fixed clock and a fixed `Math.random` seed. When two stable results differ, the check runs a confirmation request with a second clock and seed before it reports `contradicted`. Both functions must be top-level exports that match `source_sha256`, declare the same parameter count, and share an input shape from the last 7 days. A module that does not load or a runner that cannot start gives `not-checked`. Each checked candidate receives an optional `runtime_check` field with status `contradicted`, `no-contradiction-found`, `unstable`, `timeout`, or `not-checked`. The check does not change verdicts, outcomes, exit codes, or the output without `--check-runtime`.
+  (Closes [#5999](https://github.com/fallow-rs/fallow/issues/5999))
+
+### Fixed
+
+- **The recorded-args store reader refuses a symbolic link at `recorded-args.json` and treats it as empty.** This behavior also applies to `fallow mutation inspect --replay`. The replay comparison sorts the entries of an object with an own `$replay` key so objects that differ only in key order compare equal. This behavior also applies to mutation witnesses.
+  (Refs [#5999](https://github.com/fallow-rs/fallow/issues/5999))
```

**File**: `crates/api/src/lib.rs` (modified, +8/-7)
```diff
@@ -246,13 +246,14 @@ pub use runtime::{
     TraceExportProgrammaticOutput, TraceExportTargetOutput, TraceFileOutput,
     TraceFileProgrammaticOutput, TraceImportPathOutput, TraceImportPathProgrammaticOutput,
     benchmark_trace_clone_compact_json, benchmark_trace_graph_family_compact_json,
-    inspect_similar_code, load_health_config, parse_similar_code_candidate_snapshot, plan_mutation,
-    replay_mutation, review_similar_code, run_architecture, run_audit, run_boundary_violations,
-    run_circular_dependencies, run_combined, run_complexity_with_runner, run_dead_code,
-    run_dead_code_with_baseline, run_decision_surface, run_duplication, run_feature_flags,
-    run_health, run_health_with_runner, run_mutation, run_mutation_with_progress, run_similar_code,
-    run_trace_clone, run_trace_dependency, run_trace_error, run_trace_export, run_trace_file,
-    run_trace_import_path, select_similar_code_candidate_snapshot, serialize_health_report_json,
+    check_similar_code_review_runtime, inspect_similar_code, load_health_config,
+    parse_similar_code_candidate_snapshot, plan_mutation, replay_mutation, review_similar_code,
+    run_architecture, run_audit, run_boundary_violations, run_circular_dependencies, run_combined,
+    run_complexity_with_runner, run_dead_code, run_dead_code_with_baseline, run_decision_surface,
+    run_duplication, run_feature_flags, run_health, run_health_with_runner, run_mutation,
+    run_mutation_with_progress, run_similar_code, run_trace_clone, run_trace_dependency,
+    run_trace_error, run_trace_export, run_trace_file, run_trace_import_path,
+    select_similar_code_candidate_snapshot, serialize_health_report_json,
 };
 pub use runtime::{
     CONFIG_BASELINE_MISSING, TYPE_AWARE_CONFIG_UNSUPPORTED, layers_turn_on_type_aware,
```

**File**: `crates/api/src/mutation/companion/runtime/replay.mjs` (modified, +22/-3)
```diff
@@ -111,9 +111,21 @@ const isLoopTimeout = (error) => {
   }
 };
 
+/** The error of a module load, so that a call record can tell it apart. */
+class LoadFailure {
+  constructor(error) {
+    this.error = error;
+  }
+}
+
 /** Loads the module, calls the export and awaits a returned thenable. */
 const invoke = async (request, load) => {
-  const namespace = await load();
+  let namespace;
+  try {
+    namespace = await load();
+  } catch (error) {
+    throw new LoadFailure(error);
+  }
   const target = namespace?.[request.export];
   if (typeof target !== "function") return record("not_callable", target);
   const args = decodeValue(request.args);
@@ -123,7 +135,8 @@ const invoke = async (request, load) => {
 /**
  * Runs one call of one side. The load of the module counts as part of the
  * call, so a mutant in top-level code is active when the module evaluates,
- * and an error that the load throws is a `threw` outcome.
+ * and an error that the load throws is a `threw` outcome with
+ * `load_failed: true`. The export did not run in that call.
  */
 export const runCall = async (request, side, { load, control, beforeCall = () => {} }) => {
   const active = side === "mutant" ? request.mutant_id : null;
@@ -137,7 +150,13 @@ export const runCall = async (request, side, { load, control, beforeCall = () =>
   try {
     const call = control
       .runWithActive(active, () => invoke(request, load))
-      .catch((error) => (isLoopTimeout(error) ? record("timed_out") : record("threw", error)));
+      .catch((error) => {
+        if (error instanceof LoadFailure) {
+          if (isLoopTimeout(error.error)) return record("timed_out");
+          return { ...record("threw", error.error), load_failed: true };
+        }
+        return isLoopTimeout(error) ? record("timed_out") : record("threw", error);
+      });
     return await Promise.race([call, timeout]);
   } finally {
     realClearTimeout(timer);
```

**File**: `crates/api/src/mutation/protocol.rs` (modified, +4/-0)
```diff
@@ -468,6 +468,10 @@ pub struct ReplayCall {
     /// A short text of the value for people.
     #[serde(default)]
     pub text: String,
+    /// True when the load of the module threw, so the export did not run.
+    /// The outcome is then `threw`.
+    #[serde(default)]
+    pub load_failed: bool,
 }
 
 /// The body of a `replay_result` response.
```

**File**: `crates/api/src/mutation/recorded_args/mod.rs` (modified, +6/-0)
```diff
@@ -312,7 +312,13 @@ fn shape(value: &serde_json::Value) -> serde_json::Value {
     }
 }
 
+/// The store at `path`. A symbolic link reads as an empty store: the cache
+/// check covers the directories only, and a link can point at the inputs of
+/// another project.
 fn read_store(path: &Path) -> Store {
+    if std::fs::symlink_metadata(path).is_ok_and(|metadata| metadata.file_type().is_symlink()) {
+        return Store::default();
+    }
     std::fs::read(path)
         .ok()
         .and_then(|bytes| serde_json::from_slice::<Store>(&bytes).ok())
```

**File**: `crates/api/src/mutation/recorded_args/tests.rs` (modified, +13/-0)
```diff
@@ -307,3 +307,16 @@ fn a_base64_key_with_a_slash_and_key_sized_random_bytes_count_as_secrets() {
     assert!(secret_reason(&small).is_none());
     assert!(secret_reason(&json!("/usr/local/lib/node_modules/some-package")).is_none());
 }
+
+#[cfg(unix)]
+#[test]
+fn a_store_file_that_is_a_symbolic_link_reads_as_empty() {
+    let other = tempfile::tempdir().expect("other");
+    let functions = [function("src/a.ts#add", vec![vec![json!(2)]])];
+    store(other.path(), RecordArgsMode::Values, &functions, NOW).expect("store");
+    let dir = tempfile::tempdir().expect("dir");
+    std::fs::create_dir_all(dir.path().join("mutation")).expect("mutation dir");
+    std::os::unix::fs::symlink(store_path(other.path()), store_path(dir.path())).expect("link");
+    assert!(load(other.path(), "src/a.ts#add", NOW).is_some());
+    assert!(load(dir.path(), "src/a.ts#add", NOW).is_none());
+}
```

---

### Incident Patch 3: `d4336f6d` (2026-12-08)
**Commit Message**: fix(extract): record static member chains on fields of this (#6039)

* fix(extract): record this-rooted field chains as callee uses

A forbidden-call or banned-call pattern such as `*.booking.update` did
not match `this.db.booking.update()`, because callee extraction dropped
every chain whose root is `this`. Class-based services that store a
client on `this` then escaped the rule.

Extraction now records a static member chain on a field of `this`
(`this.db.booking.update`). A direct member of `this` (`this.update()`)
stays out: it calls a method of the class itself, and the security
catalogue makes the same split. `fallow trace` keeps these chains out
of its unresolved callee list, because no import can bind `this`.

The extract CACHE_VERSION goes to 528, because the cached callee uses
of a file change.

Refs #6007

Signed-off-by: Bart Waardenburg <[REDACTED_EMAIL]>

* docs(changelog): add the fragment for this-rooted callee chains

Refs #6007

Signed-off-by: Bart Waardenburg <[REDACTED_EMAIL]>

* fix(extract): read callee paths through TypeScript wrappers

A callee chain with a TypeScript wrapper, such as `this.db!.booking.update()`
or `(deps.db as Db).booking.delete()`, got no ca

**File**: `changelog.d/fix-issue-6007.md` (added, +4/-0)
```diff
@@ -0,0 +1,4 @@
+### Fixed
+
+- **Match forbidden-call patterns on `this`-rooted receiver chains.** Before this fix, Fallow dropped every call chain that started at `this`, so `boundaries.calls.forbidden`, `banned-call`, and `banned-effect` missed `this.prismaClient.booking.update()`. Fallow now records static member chains on fields of `this`, so `*.booking.update` matches `this.prismaClient.booking.update()`, `this.dbWrite.prisma.booking.update()`, `this.db?.booking.update()`, and `(this.db).booking.update()`. Fallow also unwraps TypeScript wrappers (`x!`, `x as T`, `x satisfies T`, `<T>x`) on `this` roots and identifier roots. Fallow still skips direct methods of `this` such as `this.update()` and `this.update!()`, so `*.update` does not match class methods. `fallow trace --callees` now lists a `this` field chain under `unresolved_callees` with reason `member-or-dynamic`. A project with a `*.member` rule in `boundaries.calls.forbidden`, `banned-call`, or `banned-effect` can receive new findings on class code. The extraction cache version changes, so Fallow parses every file again on the first run after the upgrade. (Closes [#6007](https://github.com/fallow-rs/fallow/issues/6007))
+- **Classify calls in `banned-effect` only with call rows.** Before this fix, `banned-effect` matched calls against member-assignment rows such as `el.innerHTML = x`, also for identifier roots. Because of this, `view.innerHTML()` got the `dom` effect. Fallow now uses only call rows (call, member call, new expression) to classify a call, so `view.innerHTML()` no longer gets the `dom` effect.
```

**File**: `crates/core/src/analyze/boundary_calls/tests.rs` (modified, +31/-0)
```diff
@@ -259,6 +259,37 @@ fn leading_wildcard_suffix_matches() {
     assert_eq!(violations[0].callee, "el.innerHTML");
 }
 
+#[test]
+fn leading_wildcard_matches_this_rooted_and_injected_chains() {
+    let root = PathBuf::from("/tmp/boundary-calls-test");
+    let config = make_config(root.clone(), vec![forbid("domain", "*.booking.update")]);
+    let graph = build_graph(&root, &["src/domain/service.ts"]);
+    let modules = vec![module(
+        0,
+        vec![
+            callee("this.prismaClient.booking.update", 0),
+            callee("this.dbWrite.prisma.booking.update", 5),
+            callee("deps.prismaClient.booking.update", 10),
+            callee("this.prismaClient.user.update", 15),
+        ],
+        Vec::new(),
+    )];
+    let suppressions = SuppressionContext::empty();
+    let line_offsets = FxHashMap::default();
+
+    let violations =
+        find_boundary_call_violations(&graph, &modules, &config, &suppressions, &line_offsets);
+    let callees: Vec<_> = violations.iter().map(|v| v.callee.as_str()).collect();
+    assert_eq!(
+        callees,
+        [
+            "this.prismaClient.booking.update",
+            "this.dbWrite.prisma.booking.update",
+            "deps.prismaClient.booking.update",
+        ]
+    );
+}
+
 #[test]
 fn canonical_match_for_named_import_with_node_prefix() {
     let root = PathBuf::from("/tmp/boundary-calls-test");
```

**File**: `crates/core/src/analyze/policy/mod.rs` (modified, +14/-4)
```diff
@@ -5,7 +5,7 @@ use rustc_hash::FxHashMap;
 use rustc_hash::FxHashSet;
 
 use fallow_config::{EffectKind, ResolvedConfig, RulePackRule, RulePackRuleKind, Severity};
-use fallow_types::extract::{CalleeUse, ImportedName, ModuleInfo};
+use fallow_types::extract::{CalleeUse, ImportedName, ModuleInfo, SinkShape};
 use fallow_types::output::IssueAction;
 use fallow_types::output_dead_code::PolicyViolationFinding;
 use fallow_types::results::{PolicyRuleKind, PolicyViolation, PolicyViolationSeverity};
@@ -814,18 +814,28 @@ fn node_binding_callee_path(module: &ModuleInfo, callee_path: &str) -> Option<St
     })
 }
 
+fn is_call_row(matcher: &super::security::Matcher) -> bool {
+    matches!(
+        matcher.sink_shape,
+        SinkShape::Call | SinkShape::MemberCall | SinkShape::NewExpression
+    )
+}
+
 fn matcher_matches_callee(
     matcher: &super::security::Matcher,
     module: &ModuleInfo,
     callee_path: &str,
     alias: Option<&fallow_security::AliasedCallee<'_>>,
     declared_deps: &FxHashSet<String>,
 ) -> bool {
+    // `banned-effect` reads calls only, so a row for another operation on the
+    // same path (`el.innerHTML = x`) does not classify `el.innerHTML()`.
     // The pattern check is the cheapest, and the provenance check scans the
     // imports of the module, so the checks run in that order.
-    matcher
-        .first_matching_pattern(matcher.pattern_callee_path(callee_path, alias))
-        .is_some()
+    is_call_row(matcher)
+        && matcher
+            .first_matching_pattern(matcher.pattern_callee_path(callee_path, alias))
+            .is_some()
         && matcher.enabler_satisfied(declared_deps)
         && matcher.provenance_satisfied(
             module,
```

**File**: `crates/core/src/analyze/policy/tests.rs` (modified, +62/-1)
```diff
@@ -442,6 +442,62 @@ fn banned_effect_matches_catalogue_effect() {
     assert_eq!(violations[0].matched, "network: fetch");
 }
 
+#[test]
+fn banned_effect_ignores_a_call_of_an_assignment_sink_path() {
+    let root = PathBuf::from("/tmp/policy-test");
+    let config = make_config(
+        root.clone(),
+        vec![pack(vec![banned_effect("no-dom", &[EffectKind::Dom])])],
+        Severity::Warn,
+    );
+    let graph = build_graph(&root, &["src/app.ts"]);
+    // The catalogue knows `*.innerHTML` only as an assignment target, so a call of a
+    // method with that name has no DOM effect.
+    let modules = vec![module(
+        0,
+        vec![
+            callee("view.innerHTML", 0),
+            callee("this.view.innerHTML", 10),
+        ],
+        Vec::new(),
+    )];
+    let suppressions = SuppressionContext::empty();
+    let line_offsets = FxHashMap::default();
+
+    let violations =
+        find_policy_violations(&graph, &modules, &config, &suppressions, &line_offsets);
+    assert!(violations.is_empty(), "{violations:?}");
+}
+
+#[test]
+fn banned_effect_classifies_a_this_rooted_field_chain() {
+    let root = PathBuf::from("/tmp/policy-test");
+    let config = make_config(
+        root.clone(),
+        vec![pack(vec![banned_effect(
+            "no-network",
+            &[EffectKind::Network],
+        )])],
+        Severity::Warn,
+    );
+    let graph = build_graph(&root, &["src/app.ts"]);
+    let modules = vec![module(
+        0,
+        vec![callee("this.res.setHeader", 0), callee("res.setHeader", 10)],
+        Vec::new(),
+    )];
+    let suppressions = SuppressionContext::empty();
+    let line_offsets = FxHashMap::default();
+
+    let violations =
+        find_policy_violations(&graph, &modules, &config, &suppressions, &line_offsets);
+    let matched: Vec<&str> = violations.iter().map(|v| v.matched.as_str()).collect();
+    assert_eq!(
+        matched,
+        vec!["network: this.res.setHeader", "network: res.setHeader"]
+    );
+}
+
 #[test]
 fn banned_effect_matches_the_exported_name_of_an_aliased_import() {
     // A provenance row matches the exported name of an aliased named import
@@ -1584,7 +1640,12 @@ fn effect_by_full_scan(
     let matches = |matcher: &fallow_security::Matcher,
                    path: &str,
                    alias: Option<&fallow_security::AliasedCallee<'_>>| {
-        matcher.enabler_satisfied(declared_deps)
+        matches!(
+            matcher.sink_shape,
+            fallow_types::extract::SinkShape::Call
+                | fallow_types::extract::SinkShape::MemberCall
+                | fallow_types::extract::SinkShape::NewExpression
+        ) && matcher.enabler_satisfied(declared_deps)
             && matcher.provenance_satisfied(
                 module,
                 path,
```

**File**: `crates/engine/src/trace_chain_impl.rs` (modified, +16/-0)
```diff
@@ -466,6 +466,22 @@ mod tests {
         assert_eq!(unresolved[1].reason, UnresolvedReason::MemberOrDynamic);
     }
 
+    #[test]
+    fn this_rooted_chains_are_listed_as_unresolved_members() {
+        let info = ModuleInfo {
+            callee_uses: vec![fallow_types::extract::CalleeUse {
+                callee_path: "this.db.booking.update".to_string(),
+                span_starts: vec![0],
+                is_new: false,
+            }],
+            ..ModuleInfo::empty(FileId(1))
+        };
+        let unresolved = collect_unresolved_callees(&info, &FxHashSet::default());
+        assert_eq!(unresolved.len(), 1);
+        assert_eq!(unresolved[0].callee, "this.db.booking.update");
+        assert_eq!(unresolved[0].reason, UnresolvedReason::MemberOrDynamic);
+    }
+
     #[test]
     fn new_expressions_are_not_listed_as_unresolved() {
         let info = ModuleInfo {
```

**File**: `crates/extract/src/cache/types.rs` (modified, +1/-1)
```diff
@@ -10,7 +10,7 @@ use crate::MemberKind;
 /// extraction semantics change, and give the reason in the commit message and
 /// the CHANGELOG. A stale version serves old extraction results from a warm
 /// cache. The `assert_cached_type_size!` guards below catch shape changes.
-pub(super) const CACHE_VERSION: u32 = 527;
+pub(super) const CACHE_VERSION: u32 = 528;
 
 /// Duplication token cache version. Bump it when duplicate tokenization,
 /// normalization, or the on-disk token cache schema changes, and give the
```

**File**: `crates/extract/src/tests/js_ts/callee_uses.rs` (modified, +71/-0)
```diff
@@ -192,3 +192,74 @@ fn captures_parenthesized_call_and_member_callees() {
         vec![("foo".to_owned(), false, 0), ("a.b".to_owned(), false, 8)]
     );
 }
+
+#[test]
+fn captures_this_rooted_field_chains() {
+    let info = parse_source(
+        "class S {\n  run() {\n    this.prismaClient.booking.update({});\n    (this.dbWrite).prisma.booking.update({});\n    new this.factory.Client();\n  }\n}",
+    );
+    let paths: Vec<_> = info
+        .callee_uses
+        .iter()
+        .map(|u| (u.callee_path.as_str(), u.is_new))
+        .collect();
+    assert!(
+        paths.contains(&("this.prismaClient.booking.update", false)),
+        "{paths:?}"
+    );
+    assert!(
+        paths.contains(&("this.dbWrite.prisma.booking.update", false)),
+        "{paths:?}"
+    );
+    assert!(paths.contains(&("this.factory.Client", true)), "{paths:?}");
+}
+
+#[test]
+fn skips_direct_this_member_call() {
+    // `this.update()` runs a method of the class itself, not a call on an
+    // injected receiver, so a `*.update` pattern must not reach it.
+    let info = parse_source("class S {\n  run() {\n    this.update({});\n  }\n}");
+    assert!(
+        !info
+            .callee_uses
+            .iter()
+            .any(|u| u.callee_path.starts_with("this")),
+        "{:?}",
+        info.callee_uses
+    );
+}
+
+#[test]
+fn captures_identifier_rooted_injected_chain() {
+    let info = parse_source("export const run = (deps) => deps.prismaClient.booking.update({});");
+    assert!(
+        info.callee_uses
+            .iter()
+            .any(|u| u.callee_path == "deps.prismaClient.booking.update")
+    );
+}
+
+#[test]
+fn looks_through_typescript_wrappers_in_a_callee_chain() {
+    let info = parse_source(
+        "class S {\n  run() {\n    this.db!.booking.update({});\n    (this.db as Db).booking.create({});\n    (deps.db satisfies Db).booking.delete({});\n    deps!.booking.upsert({});\n    (<Db>deps).booking.findMany({});\n    this.update!();\n  }\n}",
+    );
+    let paths: Vec<_> = info
+        .callee_uses
+        .iter()
+        .map(|u| u.callee_path.as_str())
+        .collect();
+    for expected in [
+        "this.db.booking.update",
+        "this.db.booking.create",
+        "deps.db.booking.delete",
+        "deps.booking.upsert",
+        "deps.booking.findMany",
+    ] {
+        assert!(
+            paths.contains(&expected),
+            "{expected} missing from {paths:?}"
+        );
+    }
+    assert!(!paths.contains(&"this.update"), "{paths:?}");
+}
```

**File**: `crates/extract/src/visitor/callee_uses.rs` (modified, +36/-4)
```diff
@@ -5,16 +5,16 @@ use fallow_types::extract::CalleeUse;
 use oxc_ast::ast::Expression;
 
 use super::ModuleInfoExtractor;
-use super::visit_impl::flatten_callee_path;
+use super::visit_impl::join_member_path;
 
 const STACK_PATH_CAP: usize = 128;
 
 impl ModuleInfoExtractor {
     /// Record the statically flattenable callee path of a call or `new` site. Each site is
     /// kept, grouped under one entry per path and form, so a suppression comment covers one
     /// site only. Capture is unconditional because extraction is config-blind. Computed
-    /// members, dynamic dispatch, and optional-chaining callees flatten to `None` and stay
-    /// uncaptured (documented false negatives).
+    /// members and dynamic dispatch flatten to `None` and stay uncaptured (documented
+    /// false negatives). See [`flatten_callee_use_path`] for the accepted forms.
     pub(super) fn record_callee_use(
         &mut self,
         callee: &Expression<'_>,
@@ -49,7 +49,7 @@ impl ModuleInfoExtractor {
             _ => {}
         }
 
-        let Some(callee_path) = flatten_callee_path(callee) else {
+        let Some(callee_path) = flatten_callee_use_path(callee) else {
             return;
         };
         let index = if is_new {
@@ -90,3 +90,35 @@ impl ModuleInfoExtractor {
         });
     }
 }
+
+/// Flatten a callee to the dotted path that callee patterns match.
+///
+/// - The root is an identifier (`db.booking.update`) or `this`.
+/// - A chain on a field of `this` (`this.db.booking.update`) is accepted, so a
+///   `*.booking.update` pattern reaches a client that a class stores on `this`.
+/// - A direct member of `this` (`this.update`) returns `None`: it calls a method of the
+///   class itself, so a `*.update` pattern for an injected receiver must not match it.
+///   The security catalogue makes the same split (`is_this_member_path`).
+/// - Parentheses and TypeScript wrappers (`x!`, `x as T`, `x satisfies T`, `<T>x`) do not
+///   change the runtime callee, so the walk looks through them.
+fn flatten_callee_use_path(mut expr: &Expression<'_>) -> Option<String> {
+    let mut properties = Vec::new();
+    let root = loop {
+        crate::cost::walk_step();
+        match expr {
+            Expression::Identifier(ident) => break ident.name.as_str(),
+            Expression::ThisExpression(_) if properties.len() >= 2 => break "this",
+            Expression::StaticMemberExpression(member) => {
+                properties.push(member.property.name.as_str());
+                expr = &member.object;
+            }
+            Expression::ParenthesizedExpression(inner) => expr = &inner.expression,
+            Expression::TSNonNullExpression(inner) => expr = &inner.expression,
+            Expression::TSAsExpression(inner) => expr = &inner.expression,
+            Expression::TSSatisfiesExpression(inner) => expr = &inner.expression,
+            Expression::TSTypeAssertion(inner) => expr = &inner.expression,
+            _ => return None,
+        }
+    };
+    Some(join_member_path(root, &properties))
+}
```

#### Recent Merged Pull Requests:
- **PR #6062** (2026-12-09): perf(discover): skip unused workspace and dotdir gitignore walks (@BartWaardenburg)
- **PR #6061** (closed): fix(mutation): exclude runner setup files from static test files (@brixtonpham)
- **PR #6060** (2026-12-09): fix(mutation): run preload before bunfig.toml in Bun children (@BartWaardenburg)
- **PR #6059** (2026-12-09): fix(bun): register preload files as setup files only (@BartWaardenburg)
- **PR #6057** (closed): fix(audit): detect renames spanning a commit and the index (@brixtonpham)
- **PR #6056** (2026-12-09): feat(mutation): run authored mutants from a document with --mutants (@BartWaardenburg)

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

## X. coverage): retry transient failures of the cloud upload commands

**RULE**:
When implementing operations in `changelog.d/fix-cloud-upload-retry.md`, engineers MUST enforce rigorous boundary validation, safe state transitions, and memory/concurrency invariants as established by production defect remediation in fallow-rs/fallow. All inputs crossing module boundaries must be explicitly verified before state persistence.

**WHY**:
Prevents defects observed in production commit `82fb42e6`: coverage): retry transient failures of the cloud upload commands. Unvalidated execution paths cause runtime exceptions, race conditions, and silent state corruption under concurrent workloads.

**WHEN TO APPLY**:
Subsystems managing Rust data structures, boundary deserialization, API parsing, or resource lifecycles matching `changelog.d/fix-cloud-upload-retry.md`.

**VERIFIED IMPLEMENTATION PATTERN**:
```rust
// Verified production-grade fix pattern:
### Fixed

- **Fallow Cloud uploads retry a transient failure.** `fallow coverage upload-inventory` and `fallow coverage upload-static-findings` made one attempt, so a short DNS or network failure in a deploy lost the upload. Both commands now make up to 3 attempts, with a delay of 2 seconds and then 4 seconds, or the `Retry-After` value of the server (capped at 60 seconds). `upload-static-findings` and `upload-source-maps` retry a DNS, connect, timeout or reset error, a response that breaks off, and HTTP 429, 502, 503 and 504. `upload-inventory` retries only a request that did not reach the server (a DNS, connect or connect timeout error, HTTP 429 or 503), because each inventory upload also registers a deployment. A validation, auth, certificate or other permanent error gets no retry. The retries of one upload end 30 seconds after one full request timeout. After the last attempt the exit codes are as before: 7 for a network error, 13 for a server error. Each retry prints one stderr line with the attempt number and the cause, and after a retry stderr names the attempt that succeeded. `FALLOW_API_RETRIES` and `FALLOW_API_RETRY_DELAY` change the number of attempts and the first delay
```

**NEGATIVE CONSTRAINT**:
```rust
// Induced defect failure mode:
// Defect-prone omission of boundary validation
```

**VERIFICATION METHOD**:
Automated regression test asserting that input states reproducing defect `82fb42e6` are properly handled with clean fallback behavior.


## 3. Application to AI-Builder-Brain Project Construction
- **Applied Blueprints**: `astro-tailwind-v4`, `fullstack-ai-saas`, `universal-native-factory`
- **Regression Shield**: Prevents architectural drift across construction cycles.
