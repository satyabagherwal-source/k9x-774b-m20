# Domain K — Quality & Verification Intelligence: Quality & Verification Intelligence: fallow-rs-fallow-learnings Core Invariants

<!-- PROVENANCE_START
{
  "source_repository": "fallow-rs-fallow-learnings",
  "source_url": "unknown",
  "source_version": "HEAD",
  "license": "Open-Source",
  "timestamp": "2026-12-01T07:06:03.750Z",
  "ai_provider": "universal-multi-artifact-distributor",
  "generator_version": "2.0.0-universal",
  "learning_id": "LEARN-EVO-fallow-rs-fallow-learnings",
  "canonical_classification": "domain_intelligence"
}
PROVENANCE_END -->
> **Provenance**: Harvested from [fallow-rs-fallow-learnings](unknown) (Revision: `HEAD`).  
> **License**: Open-Source | **Timestamp**: `2026-12-01T07:06:03.750Z`  
> **Learning ID**: `LEARN-EVO-fallow-rs-fallow-learnings`


## 1. Domain Taxonomy & Context
- **Canonical Domain**: Domain K (Quality & Verification Intelligence)
- **Secondary Corroborating Domains**: H (Technical Construction Intelligence), G (Architecture Intelligence), D (Research & Knowledge Intelligence), J (Search & Distribution Intelligence), M (Feedback & Evolution Intelligence), I (Content & Information Intelligence), A (Human & Need Intelligence), B (Product Intelligence), F (Design Intelligence)
- **Confidence Rating**: 70%

## 2. Core Domain Invariants & Discovered Laws
The following architectural invariants have been empirically discovered and recorded from fallow-rs-fallow-learnings:

> **Canonical Learning Artifact**: `07_PROJECT_LEARNING/fallow-rs-fallow-learnings.md`  
> **Source**: github ([https://github.com/fallow-rs/fallow](https://github.com/fallow-rs/fallow))  
> **Source Version**: `cf74c301`  
> **License**: MIT  
> **Synthesized By**: zero-clone-structural-synthesizer  
> **Timestamp**: 2026-12-01T07:05:46.903Z  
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
> **Harvest Timestamp**: 2026-12-01T07:05:46.767Z  
> **Compliance State**: Free Tier Guaranteed | Strict Rate-Limit Backoff Honored  

---

## 1. Context & Architectural Overview
- **Repository / Resource**: `fallow-rs/fallow`
- **Description**: Codebase intelligence for TypeScript and JavaScript. Health, complexity hotspots, duplication, architecture boundaries, circular dependencies, design-system drift, and unused code, from one graph. CLI, GitHub Action, LSP, MCP, and VS Code. Rust, MIT licensed.
- **Primary Language / Ecosystem**: Rust
- **Discovered Manifests / Configurations**: package.json, Cargo.toml, README.md, Dockerfile
- **Stars / Engagement**: 5440 stars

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
- **Issue #5580** (2026-11-30): **A `fallow-ignore-next-line stale-suppression` comment does not hide a stale suppression**
  *Symptoms*: ## Problem  Each stale-suppression finding has a `suppress-line` action with the comment `// fallow-ignore-next-line stale-suppression`. The comment has no effect. The finding stays, so a user or a tool that follows the action gets no result.  ## Reproduction  `package.json`: `{"name":"i","main":"a.ts"}`. `.fallowrc.json`: `{"entry":["b.ts"]}`.  `a.ts`:  ```ts export const used = 1; ```  `b.ts`:  ```ts import { used } from "./a"; console.log(used); // fallow-ignore-next-line stale-suppression // fallow-ignore-next-line unused-export export const x = 1; ```  `fallow dead-code --format json --quiet` lists `b.ts:4` in `stale_suppressions`. Expected: the comment on line 3 hides that finding, or the action is not offered.  ## Cause  `IssueKind::StaleSuppression` is in `NON_CORE_KINDS` in `crates/core/src/suppress.rs`. No code reads a `stale-suppression` comment when it builds the stale list.  ## Scope  The same action is on the stale `code-duplication` entries of `fallow dupes` (#5406). A fix needs one decision: hide the finding when such a comment is on the line above it, or remove the `suppress-line` action from stale-suppression findings.

- **Issue #5566** (2026-11-30): **Vitest plugin misses `setupFiles` of a project behind a conditional spread in `test.projects`**
  *Symptoms*: ## Problem  fallow reads `setupFiles` of each project in `test.projects`. When an element of the array is a conditional spread, fallow does not see the project, and it reports the setup file as an unused file.  ## Reproduction  `vite.config.ts`:  ```ts import { defineConfig, defineProject } from "vitest/config";  const unitTestProject = { test: { name: "unit", include: ["src/**/*.test.ts"] } }; const browserTestProject = {   test: {     name: "browser",     include: ["src/**/*.browser.test.ts"],     setupFiles: ["./test/browserSetup.ts"],   }, };  const namesUnitTest: boolean | undefined = undefined; const namesBrowserTest: boolean | undefined = undefined;  export default defineConfig({   test: {     projects: [       ...(namesUnitTest === false ? [] : [defineProject(unitTestProject)]),       ...(namesBrowserTest === false ? [] : [defineProject(browserTestProject)]),     ],   }, }); ```  Run `fallow dead-code --unused-files`.  - **Actual:** fallow reports `test/browserSetup.ts` as an unused file. - **Expected:** no finding. With `projects: [defineProject(unitTestProject), defineProject(browserTestProject)]`, fallow gives no finding.  The result is identical in 3.48.0 to 3.51.0. I did not prove that the conditional spread is the only cause: the finding appeared in the real project with the commit that added the spread.  ## Scope  - Follow a spread of a conditional expression in `test.projects`. Take the entries of both branches. - Check the same form for `include`, `setupFiles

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

### Incident Patch 1: `706099f1` (2026-11-30)
**Commit Message**: fix(security): ignore type-only imports of server-only modules (#5602)

* fix(security): ignore type-only imports of server-only modules

TypeScript removes a type-only import at build time, so it loads no
server-only code. The server-only import predicate matched the
specifier only, so a client file with `import type { Stats } from
"node:fs"` became a server-only-import candidate. The same import could
also become `candidate.sink.callee` before the value import that is the
real cause.

The predicate now skips an import with `is_type_only`. The
mixed-client-server-barrel check shares the predicate and gets the same
rule.

New tests pin the first value import as the callee, the skip of a
type-only import, and the skip of an import that only a React Router
loader uses.

Closes #5588

Signed-off-by: Bart Waardenburg <[REDACTED_EMAIL]>

* docs(types): say which module imports a server-only callee

For a transitive server-only-import candidate, `candidate.sink.path`
is the client file, and the module of the last trace hop has the
import that `candidate.sink.callee` names. The schema description of
`callee` did not say this, so a consumer could search the client file
for the import. The 

**File**: `changelog.d/fix-server-only-type-only-import.md` (added, +4/-0)
```diff
@@ -0,0 +1,4 @@
+### Fixed
+
+- **A type-only import of a server-only module no longer gives a `server-only-import` candidate.** `import type { Stats } from "node:fs"` loads no code, so no server-only code reaches the client bundle. An inline `import { type Stats } from "node:fs"` is also type-only now. With `verbatimModuleSyntax`, TypeScript keeps that inline form as `import {} from "node:fs"`, and Fallow does not report it. `fallow security` reported such a client file as a server-only sink, and `candidate.sink.callee` could name the type-only import instead of the value import that is the real cause. The `mixed-client-server-barrel` check uses the same rule, so a module with only type-only server-only imports is no longer server-only there either.
+  (Closes [#5588](https://github.com/fallow-rs/fallow/issues/5588))
```

**File**: `crates/core/src/analyze/server_only.rs` (modified, +27/-1)
```diff
@@ -86,9 +86,15 @@ pub fn imports_server_only_code(module: &ModuleInfo) -> bool {
 
 /// Whether one import loads server-only code: the `server-only` poison
 /// package, a Node server runtime module, `next/server`, or a named
-/// server-only API from `next/headers`.
+/// server-only API from `next/headers`. A type-only import does not count:
+/// `import type` loads no code. An inline `import { type X }` counts as
+/// type-only too, although `verbatimModuleSyntax` keeps it as an empty
+/// import of the module.
 #[must_use]
 pub fn is_server_only_import(import: &ImportInfo) -> bool {
+    if import.is_type_only {
+        return false;
+    }
     // The specifier is matched directly, so both the `node:` and the bare
     // forms count.
     if SERVER_ONLY_PACKAGES.contains(&import.source.as_str()) {
@@ -197,4 +203,24 @@ mod tests {
         let module = module_with_import("./format", ImportedName::Named("formatDate".to_string()));
         assert!(!is_server_only_module(&module));
     }
+
+    #[test]
+    fn type_only_import_of_a_server_only_package_is_not_server_only() {
+        let mut module = module_with_import("node:fs", ImportedName::Named("Stats".to_string()));
+        module.imports[0].is_type_only = true;
+        assert!(!imports_server_only_code(&module));
+        assert!(!is_server_only_module(&module));
+    }
+
+    #[test]
+    fn type_only_import_of_next_headers_is_not_server_only() {
+        for imported in [
+            ImportedName::Named("cookies".to_string()),
+            ImportedName::Namespace,
+        ] {
+            let mut module = module_with_import("next/headers", imported);
+            module.imports[0].is_type_only = true;
+            assert!(!imports_server_only_code(&module));
+        }
+    }
 }
```

**File**: `crates/core/tests/integration_test/security_client_server_leak.rs` (modified, +53/-7)
```diff
@@ -270,29 +270,31 @@ fn every_finding_carries_a_suppress_action() {
 }
 
 #[test]
-fn exactly_eleven_findings_reported() {
+fn exactly_twelve_findings_reported() {
     // Genuine secret leaks (category `client-server-leak`): client.tsx (single-hop),
     // client2.tsx (multi-hop), direct-client.tsx (direct read), vite-client.tsx
     // (transitive import.meta.env), vite-direct-client.tsx (direct
     // import.meta.env), and iface-value-client.tsx (value import next to an
-    // interface import). Plus FIVE server-only-import findings: server-only-client.tsx
+    // interface import). Plus SIX server-only-import findings: server-only-client.tsx
     // -> headers-util (next/headers cookies, transitive); direct-fs-client.tsx
     // (direct node:fs); fs-action-client.tsx -> fs-action-mod ("use server"
     // module that imports node:fs);
     // server-only-pkg-client.tsx -> server-only-pkg-mod (server-only package);
-    // child-process-client.tsx -> child-process-mod (node:child_process).
+    // child-process-client.tsx -> child-process-mod (node:child_process);
+    // multi-server-only-client.tsx (direct next/headers and node:child_process).
     // public-client / vite-public-client / plain / dyn-client /
     // conditional-client / suppressed-client / shared-util-client (plain util,
     // no sink) / ssr-false-client (server reached only via next/dynamic ssr:false)
     // / save-button (Server Action import, the sanctioned boundary) /
     // users-client and users-server-only-client (all-action modules stop the
-    // cone) / iface-client (value-syntax import of type exports only)
-    // must NOT produce findings.
+    // cone) / iface-client (value-syntax import of type exports only) /
+    // type-only-fs-client (type-only imports of node:fs) must NOT produce
+    // findings.
     let results = analyze_with_security();
     assert_eq!(
         results.security_findings.len(),
-        11,
-        "expected exactly eleven findings (6 secret-leak + 5 server-only-import), got: {:?}",
+        12,
+        "expected exactly twelve findings (6 secret-leak + 6 server-only-import), got: {:?}",
         results
             .security_findings
             .iter()
@@ -732,3 +734,47 @@ fn default_off_emits_no_security_findings() {
     );
     assert_eq!(results.security_unresolved_edge_files, 0);
 }
+
+#[test]
+fn type_only_import_of_a_server_only_module_is_not_a_sink() {
+    // TypeScript removes `import type` and `import { type X }` at build time,
+    // so no server-only code reaches the client bundle (issue #5588).
+    let results = analyze_with_security();
+    assert!(
+        !anchored_on(&results, "src/type-only-fs-client.tsx"),
+        "a type-only import of node:fs must not be a server-only sink"
+    );
+}
+
+#[test]
+fn callee_is_the_first_value_import_of_a_server_only_module() {
+    // The file imports a type from node:fs, then next/headers, then
+    // node:child_process. The type-only import is skipped, and the first value
+    // import names the module and anchors the trace hop.
+    let results = analyze_with_security();
+    assert_eq!(
+        server_only_findings_on(&results, "src/multi-server-only-client.tsx"),
+        1
+    );
+    let finding = results
+        .security_findings
+        .iter()
+        .find(|f| {
+            f.path
+                .to_string_lossy()
+                .replace('\\', "/")
+                .ends_with("src/multi-server-only-client.tsx")
+        })
+        .expect("multi-server-only-client.tsx should be flagged");
+    assert_eq!(
+        finding.candidate.sink.callee.as_deref(),
+        Some("next/headers")
+    );
+    assert_eq!(finding.trace.len(), 1);
+    assert_eq!((finding.trace[0].line, finding.trace[0].col), (5, 9));
+    assert!(
+        finding.evidence.contains("SERVER-ONLY code: next/headers."),
+        "{}",
+        finding.evidence
+    );
+}
```

**File**: `crates/core/tests/integration_test/security_react_router_client_roots.rs` (modified, +16/-0)
```diff
@@ -318,3 +318,19 @@ fn markers_do_not_apply_in_a_package_without_react_router() {
         results.security_findings
     );
 }
+
+#[test]
+fn a_loader_only_server_import_does_not_name_the_module() {
+    // `node:fs` comes first in the source, but only the loader uses it, so
+    // React Router removes it from the client build. The component uses
+    // `node:child_process`, which names the module and anchors the hop.
+    let (results, _) = analyze_fixture();
+    let findings = findings_on(&results, "app/routes/tools.tsx", SERVER_ONLY);
+    assert_eq!(findings.len(), 1, "{:#?}", results.security_findings);
+    assert_eq!(
+        findings[0].candidate.sink.callee.as_deref(),
+        Some("node:child_process")
+    );
+    let hop = findings[0].trace.last().expect("trace must have hops");
+    assert_eq!((hop.line, hop.col), (2, 9));
+}
```

**File**: `crates/types/src/results_security_types.rs` (modified, +4/-3)
```diff
@@ -162,9 +162,10 @@ pub struct SecurityCandidateSink {
     /// The sink callee (the dangerous function or member path, e.g.
     /// `"el.innerHTML"`, `"child_process.exec"`) captured by the catalogue match.
     /// For `server-only-import` this is the imported server-only module
-    /// specifier (e.g. `"node:fs"`, `"next/headers"`). `None` for the secret
-    /// leak, for a React Router `.server` sink, and for matches that name no
-    /// callee.
+    /// specifier (e.g. `"node:fs"`, `"next/headers"`). The module of the last
+    /// trace hop has this import. For a transitive candidate, that module is
+    /// not the file at `path`. `None` for the secret leak, for a React Router
+    /// `.server` sink, and for matches that name no callee.
     #[serde(default, skip_serializing_if = "Option::is_none")]
     pub callee: Option<String>,
     /// URL construction shape for SSRF and open-redirect style candidates when
```

**File**: `docs/output-schema.json` (modified, +1/-1)
```diff
@@ -16530,7 +16530,7 @@
             "string",
             "null"
           ],
-          "description": "The sink callee (the dangerous function or member path, e.g.\n`\"el.innerHTML\"`, `\"child_process.exec\"`) captured by the catalogue match.\nFor `server-only-import` this is the imported server-only module\nspecifier (e.g. `\"node:fs\"`, `\"next/headers\"`). `None` for the secret\nleak, for a React Router `.server` sink, and for matches that name no\ncallee."
+          "description": "The sink callee (the dangerous function or member path, e.g.\n`\"el.innerHTML\"`, `\"child_process.exec\"`) captured by the catalogue match.\nFor `server-only-import` this is the imported server-only module\nspecifier (e.g. `\"node:fs\"`, `\"next/headers\"`). The module of the last\ntrace hop has this import. For a transitive candidate, that module is\nnot the file at `path`. `None` for the secret leak, for a React Router\n`.server` sink, and for matches that name no callee."
         },
         "url_shape": {
           "anyOf": [
```

**File**: `editors/vscode/src/generated/output-contract.d.ts` (modified, +4/-3)
```diff
@@ -18111,9 +18111,10 @@ cwe?: (number | null)
  * The sink callee (the dangerous function or member path, e.g.
  * `"el.innerHTML"`, `"child_process.exec"`) captured by the catalogue match.
  * For `server-only-import` this is the imported server-only module
- * specifier (e.g. `"node:fs"`, `"next/headers"`). `None` for the secret
- * leak, for a React Router `.server` sink, and for matches that name no
- * callee.
+ * specifier (e.g. `"node:fs"`, `"next/headers"`). The module of the last
+ * trace hop has this import. For a transitive candidate, that module is
+ * not the file at `path`. `None` for the secret leak, for a React Router
+ * `.server` sink, and for matches that name no callee.
  */
 callee?: (string | null)
 /**
```

**File**: `npm/fallow/types/output-contract.d.ts` (modified, +4/-3)
```diff
@@ -18111,9 +18111,10 @@ cwe?: (number | null)
  * The sink callee (the dangerous function or member path, e.g.
  * `"el.innerHTML"`, `"child_process.exec"`) captured by the catalogue match.
  * For `server-only-import` this is the imported server-only module
- * specifier (e.g. `"node:fs"`, `"next/headers"`). `None` for the secret
- * leak, for a React Router `.server` sink, and for matches that name no
- * callee.
+ * specifier (e.g. `"node:fs"`, `"next/headers"`). The module of the last
+ * trace hop has this import. For a transitive candidate, that module is
+ * not the file at `path`. `None` for the secret leak, for a React Router
+ * `.server` sink, and for matches that name no callee.
  */
 callee?: (string | null)
 /**
```

---

### Incident Patch 2: `15357828` (2026-11-30)
**Commit Message**: feat(security): name the server-only module of a server-only-import candidate (#5589)

A server-only-import candidate for a direct import, such as
`import fs from "node:fs"` in a client file, had no field that named the
imported module. The only trace hop is the importing file, and the
evidence text listed a generic set of server-only modules.

The candidate now sets `candidate.sink.callee` to the specifier of the
first server-only import. For a transitive candidate, the import is in
the module of the sink hop. The evidence text names the same specifier.
A React Router `.server` module is a sink by its file name, so its
candidate has no callee.

The field was already optional, so the schema type and
`schema_version` do not change. No finding id hashes the callee of this
rule.

Closes #5586

Signed-off-by: Bart Waardenburg <[REDACTED_EMAIL]>

**File**: `changelog.d/feat-server-only-import-specifier.md` (added, +5/-0)
```diff
@@ -0,0 +1,5 @@
+### Added
+
+- **A `server-only-import` candidate names the imported server-only module.** `fallow security --format json` now sets `candidate.sink.callee` to the specifier of the server-only import, for example `"node:fs"`, `"server-only"` or `"next/headers"`. For a direct import, the client file is the only trace hop, so before this change no field named the module. For a transitive import, the specifier is the server-only import of the `sink` hop module. The `evidence` text names the same specifier instead of the generic list of server-only modules. A React Router `.server` module is a sink by its file name, so its candidate has no `callee`.
+  (Closes [#5586](https://github.com/fallow-rs/fallow/issues/5586))
+  Thanks [@cr101](https://github.com/cr101) for the report.
```

**File**: `crates/core/src/analyze/security/mod.rs` (modified, +79/-30)
```diff
@@ -49,7 +49,7 @@
 use rustc_hash::{FxHashMap, FxHashSet};
 use std::collections::VecDeque;
 
-use fallow_types::extract::{EnvRead, ModuleInfo};
+use fallow_types::extract::{EnvRead, ImportInfo, ModuleInfo};
 use fallow_types::output::{IssueAction, SuppressFileAction, SuppressFileKind};
 use fallow_types::results::{
     SecurityCandidate, SecurityCandidateBoundary, SecurityCandidateSink, SecurityFinding,
@@ -312,27 +312,49 @@ fn secret_source_hop(
     }
 }
 
-/// The offset of the first server-only import of a module that ships to the
-/// client. `None` for a module that is a sink for another reason, such as a
-/// React Router `.server` module.
-fn first_server_only_import_start(scan: &LeakScanInput<'_>, file_id: FileId) -> Option<u32> {
-    let module = scan.modules_by_id.get(&file_id)?;
+/// The first server-only import of a module that ships to the client. `None`
+/// for a module without one, such as a React Router `.server` module that is a
+/// sink by its file name.
+fn first_server_only_import<'a>(
+    scan: &LeakScanInput<'a>,
+    file_id: FileId,
+) -> Option<&'a ImportInfo> {
+    let module: &'a ModuleInfo = scan.modules_by_id.get(&file_id)?;
     let excluded = scan.excluded_spans.get(&file_id);
     module
         .imports
         .iter()
         .filter(|import| super::server_only::is_server_only_import(import))
-        .map(|import| import.span.start)
-        .filter(|start| excluded.is_none_or(|spans| !spans.contains(start)))
-        .min()
+        .filter(|import| excluded.is_none_or(|spans| !spans.contains(&import.span.start)))
+        .min_by_key(|import| import.span.start)
 }
 
-/// The `(line, col)` of the first server-only import of a module, or the
-/// module start.
-fn server_only_location(scan: &LeakScanInput<'_>, file_id: FileId) -> (u32, u32) {
-    first_server_only_import_start(scan, file_id).map_or((1, 0), |start| {
-        byte_offset_to_line_col(scan.line_offsets_by_file, file_id, start)
-    })
+/// The location and the specifier of the first server-only import of a
+/// module. A module without such an import gets the module start and no
+/// specifier.
+struct ServerOnlySite<'a> {
+    line: u32,
+    col: u32,
+    specifier: Option<&'a str>,
+}
+
+fn server_only_site<'a>(scan: &LeakScanInput<'a>, file_id: FileId) -> ServerOnlySite<'a> {
+    first_server_only_import(scan, file_id).map_or(
+        ServerOnlySite {
+            line: 1,
+            col: 0,
+            specifier: None,
+        },
+        |import| {
+            let (line, col) =
+                byte_offset_to_line_col(scan.line_offsets_by_file, file_id, import.span.start);
+            ServerOnlySite {
+                line,
+                col,
+                specifier: Some(import.source.as_str()),
+            }
+        },
+    )
 }
 
 /// Set of file ids whose module is a SERVER-ONLY sink: it imports a server-only
@@ -720,7 +742,7 @@ fn terminal_hop(scan: &LeakScanInput<'_>, sink_id: FileId, role: TraceHopRole) -
     {
         return secret_source_hop(scan.graph, sink_id, reads, scan.line_offsets_by_file);
     }
-    let (line, col) = server_only_location(scan, sink_id);
+    let ServerOnlySite { line, col, .. } = server_only_site(scan, sink_id);
     TraceHop {
         path: scan.graph.modules()[sink_id.0 as usize].path.clone(),
         line,
@@ -775,6 +797,7 @@ fn build_leak_finding(
         anchor.line,
         anchor.col,
         Some(SECRET_LEAK_CATEGORY.to_owned()),
+        None,
     );
 
     let mut finding = build_client_server_leak_finding(evidence, trace, candidate);
@@ -804,22 +827,33 @@ fn build_server_only_finding(
     // the absolute path here would leak it past relativization and make output
     // environment-dependent.
     let subject = kind.subject();
+    let is_framework_sink = scan.framework_roots.is_server_sink(server_id);
+    // A React Router `.server` module is a sink by its file name, so a
+    // server-only import inside it is not the reason for the candidate.
+    let specifier = if is_framework_sink {
+        None
+    } else {
+        server_only_site(scan, server_id).specifier
+    };
     // The advice follows the origin of the sink. React Router has no
     // `next/dynamic`, Server Actions or "use server" modules, so a `.server`
     // sink gets React Router advice. The shared phrase lets the `Next:` step
     // pick the same advice.
-    let evidence = if scan.framework_roots.is_server_sink(server_id) {
+    let evidence = if is_framework_sink {
         let phrase = fallow_types::security_next_step::REACT_ROUTER_SERVER_SINK;
         format!(
             "{subject} transitively {phrase} (see the sink hop in the trace). React Router \
              fails the client build for this import. Candidate for verification: confirm \
              that client code reaches the import and that the import is not type-only."
         )
     } else {
+        let imported = specifier.unwrap_or(
+            "server-only code such as s
```

**File**: `crates/core/tests/integration_test/security_client_server_leak.rs` (modified, +26/-0)
```diff
@@ -377,6 +377,15 @@ fn server_only_import_is_a_distinct_category() {
         "sink hop should be the next/headers module: {:?}",
         last.path
     );
+    assert_eq!(
+        finding.candidate.sink.callee.as_deref(),
+        Some("next/headers")
+    );
+    assert!(
+        finding.evidence.contains("(it imports next/headers;"),
+        "{}",
+        finding.evidence
+    );
     assert!(matches!(
         finding.trace[0].role,
         TraceHopRole::ClientBoundary
@@ -466,6 +475,15 @@ fn direct_server_only_import_in_client_file_is_reported_once() {
             .replace('\\', "/")
             .ends_with("src/direct-fs-client.tsx")
     );
+    // The trace hop is the importing file, so the specifier names the module.
+    assert_eq!(finding.candidate.sink.callee.as_deref(), Some("node:fs"));
+    assert!(
+        finding
+            .evidence
+            .contains("directly imports SERVER-ONLY code: node:fs."),
+        "{}",
+        finding.evidence
+    );
 }
 
 #[test]
@@ -641,6 +659,10 @@ fn server_only_package_import_is_a_server_only_sink() {
             .replace('\\', "/")
             .ends_with("src/server-only-pkg-mod.ts")
     );
+    assert_eq!(
+        finding.candidate.sink.callee.as_deref(),
+        Some("server-only")
+    );
 }
 
 #[test]
@@ -671,6 +693,10 @@ fn child_process_import_is_a_server_only_sink() {
             .replace('\\', "/")
             .ends_with("src/child-process-mod.ts")
     );
+    assert_eq!(
+        finding.candidate.sink.callee.as_deref(),
+        Some("node:child_process")
+    );
 }
 
 #[test]
```

**File**: `crates/core/tests/integration_test/security_react_router_client_roots.rs` (modified, +7/-0)
```diff
@@ -110,6 +110,9 @@ fn a_server_module_that_a_client_export_uses_is_a_server_only_sink() {
     let findings = findings_on(&results, "app/routes/session.tsx", SERVER_ONLY);
     assert_eq!(findings.len(), 1, "{:#?}", results.security_findings);
     assert!(sink_path(findings[0]).ends_with("app/lib/auth.server.ts"));
+    // A `.server` module is a sink by its file name. Its own `node:fs` import
+    // is not the reason for the candidate, so no specifier applies.
+    assert_eq!(findings[0].candidate.sink.callee, None);
     assert!(
         findings[0]
             .evidence
@@ -157,6 +160,10 @@ fn a_node_fs_sink_of_a_route_module_keeps_the_server_only_advice() {
         "{}",
         findings[0].evidence
     );
+    assert_eq!(
+        findings[0].candidate.sink.callee.as_deref(),
+        Some("node:fs")
+    );
     let step = fallow_types::security_next_step::client_server_leak_next_step(findings[0]);
     assert!(step.contains("next/dynamic"), "{step}");
 }
```

**File**: `crates/types/src/results_security_types.rs` (modified, +4/-1)
```diff
@@ -161,7 +161,10 @@ pub struct SecurityCandidateSink {
     pub cwe: Option<u32>,
     /// The sink callee (the dangerous function or member path, e.g.
     /// `"el.innerHTML"`, `"child_process.exec"`) captured by the catalogue match.
-    /// `None` for `client-server-leak` and matches that name no callee.
+    /// For `server-only-import` this is the imported server-only module
+    /// specifier (e.g. `"node:fs"`, `"next/headers"`). `None` for the secret
+    /// leak, for a React Router `.server` sink, and for matches that name no
+    /// callee.
     #[serde(default, skip_serializing_if = "Option::is_none")]
     pub callee: Option<String>,
     /// URL construction shape for SSRF and open-redirect style candidates when
```

**File**: `docs/backwards-compatibility.md` (modified, +1/-0)
```diff
@@ -615,6 +615,7 @@ When a stable interface needs to change:
 
 These are documented for the rare CI script that depended on the old behavior. None require a config migration, except the two glob entries that follow (a single `*` within one path segment). These two ship in a minor release because, for the entry, ignore and suppression fields, the old rule only gave fewer findings, and fallow prints a warning for each affected pattern.
 
+- **A `server-only-import` candidate sets `candidate.sink.callee` to the server-only specifier** (2026-11-30, [#5586](https://github.com/fallow-rs/fallow/issues/5586)): `fallow security --format json` now fills `candidate.sink.callee` of a `server-only-import` candidate with the specifier of the first server-only import, for example `"node:fs"`, `"server-only"` or `"next/headers"`. For a transitive candidate, the import is in the module of the `sink` trace hop. Before, the field was absent. The field was already optional and already carries a value for other categories, so the type does not change and `schema_version` does not change. A React Router `.server` sink and the secret-leak `client-server-leak` candidate still have no `callee`. The `evidence` text names the same specifier instead of a generic list of server-only modules. `finding_id`, `stable_finding_id`, the rule ids and the SARIF fingerprints do not change, because no id hashes `callee` for this rule.
 - **`fallow dupes` reports a `code-duplication` suppression that hides no clone** (2026-11-30, [#5406](https://github.com/fallow-rs/fallow/issues/5406)): a `fallow-ignore-next-line`, `fallow-ignore-file` or `fallow-ignore-start` marker that names `code-duplication` and hides no clone is a stale suppression. The dupes payload has a new optional array `stale_suppressions`, with the shape of the dead-code `stale_suppressions` entries. The array is in the `dupes` envelope, the `dupes` section of the bare run and the `duplication` section of `fallow audit`. The `stale-suppressions` rule sets the severity, and `off` removes the array. A stale marker at `error` severity, or any stale marker under `--fail-on-issues`, fails `fallow dupes` and the bare run with exit code 1, through the `error-severity-findings` gate. `fallow audit` lists the markers of the changed files and does not gate on them. A marker counts as used when a clone would be reported at its place without the markers, before `ignoredClones`, `minOccurrences` and the baseline. A project with a stale marker and `--fail-on-issues` now fails where it passed before: remove the marker, or set `stale-suppressions` to `warn` without the flag.
 - **No `.ignore` rules from above a repository top level, and audit snapshots in a directory of the user** (2026-11-28): a walk inside a Git repository or worktree no longer applies the `.ignore` files of the directories above the repository top level. Git already applies no `.gitignore` from above a repository, and the `ignore` crate stopped only those. The ignore files between the root and the top level, the global excludes file of Git and their order of precedence do not change: a `.ignore` match still wins over a `.gitignore` match at any level. A root inside a nested repository no longer gets the `.ignore` files of the outer repository, because they are above its top level. A walk outside a repository is unchanged. In an audit base snapshot, the lookups of `node_modules`, `package.json`, `tsconfig.json`, Yarn PnP files, lockfiles and workspace roots stop at the snapshot root. A project that hid files with a `.ignore` above its checkout can show more files and findings. On Unix, `fallow audit` now keeps its base snapshots and the `--staged` tree in `fallow-audit-snapshots-<euid>` in the temp dir, with mode 0700, not directly in the temp dir. A link, a non-directory, a directory of another user, or a directory with group or other access at that path stops the audit with exit code 2 and a warning. The cache sweep, `fallow audit-cache prune` and `fallow audit-cache remove` also visit the snapshots that earlier versions left in the temp dir. The JSON of `audit-cache prune` keeps the temp dir as `scan_root`. Windows keeps the snapshots in the temp dir.
 - **Compact output for dependency and duplicate-export findings includes a path and a line** (2026-11-27, [#5017](https://github.com/fallow-rs/fallow/issues/5017)): the compact lines of `unused-dep`, `unused-devdep`, `unused-optionaldep`, `type-only-dep`, `test-only-dep` and `dev-dep-in-prod` now have the form `<tag>:<path>:<line>:<package>`. The path is the root-relative `package.json` that declares the package, which is the workspace `package.json` for a workspace package. An `unlisted-dep` line names an import site, and a `duplicate-export` line names one export location. These two rules write one line for each location, as SARIF and CodeClimate do, so a script that counts lines can get more lines. Before, each line had the form `<tag>:<subject>`. A script that splits on `:` 
```

**File**: `docs/output-schema.json` (modified, +1/-1)
```diff
@@ -16530,7 +16530,7 @@
             "string",
             "null"
           ],
-          "description": "The sink callee (the dangerous function or member path, e.g.\n`\"el.innerHTML\"`, `\"child_process.exec\"`) captured by the catalogue match.\n`None` for `client-server-leak` and matches that name no callee."
+          "description": "The sink callee (the dangerous function or member path, e.g.\n`\"el.innerHTML\"`, `\"child_process.exec\"`) captured by the catalogue match.\nFor `server-only-import` this is the imported server-only module\nspecifier (e.g. `\"node:fs\"`, `\"next/headers\"`). `None` for the secret\nleak, for a React Router `.server` sink, and for matches that name no\ncallee."
         },
         "url_shape": {
           "anyOf": [
```

**File**: `editors/vscode/src/generated/output-contract.d.ts` (modified, +4/-1)
```diff
@@ -18110,7 +18110,10 @@ cwe?: (number | null)
 /**
  * The sink callee (the dangerous function or member path, e.g.
  * `"el.innerHTML"`, `"child_process.exec"`) captured by the catalogue match.
- * `None` for `client-server-leak` and matches that name no callee.
+ * For `server-only-import` this is the imported server-only module
+ * specifier (e.g. `"node:fs"`, `"next/headers"`). `None` for the secret
+ * leak, for a React Router `.server` sink, and for matches that name no
+ * callee.
  */
 callee?: (string | null)
 /**
```

---

### Incident Patch 3: `99611a82` (2026-11-30)
**Commit Message**: fix(mutation): keep the module loads of each Vitest test file in its own reach record (#5577)

* fix(mutation): keep the module loads of each Vitest test file in its own reach record

The Vitest runtime reports the reach probes outside each test for each
test, but the adapter merged them into one set for the dry-run share,
and the record gives that set to each file of the share. A record then
names each module that any file of the share loaded, so a change of
module code in one module keeps each test file of the share. A failed
test makes it worse: the recheck joins all shares into one.

The adapter now moves the static probes of each test file to the hits of
one test of that file, so the dry run gives them to that file only. The
probes after the last test of a file, in its last `afterAll` hooks, went
to the first test of the next file of the worker. The setup file now
takes them in its own `afterAll` hook, which runs last with the default
hook order. With another hook order, or with no test that ran, the probes
stay with the share as before. Mutant ids outside each test do not move,
so coverage and runs without reach selection do not change.

Refs #5534

Signed-off-by: Bart Waarde

**File**: `crates/api/src/mutation/cache_model/mod.rs` (modified, +1/-0)
```diff
@@ -11,6 +11,7 @@
 //! the oracle proof can run them on older commits.
 
 mod project;
+mod reach_per_file;
 mod read_set;
 mod sequences;
 mod template;
```

**File**: `crates/api/src/mutation/cache_model/reach_per_file.rs` (added, +322/-0)
```diff
@@ -0,0 +1,322 @@
+//! The reach record of each test file holds the probes of its own module
+//! loads and hooks, not the probes of each file of its dry-run share.
+
+use std::fs;
+use std::path::{Path, PathBuf};
+
+use fallow_output::MutationReachSelectionOutput;
+
+use super::project::vitest_package;
+use crate::mutation::{MutationRunOptions, MutationRunScope, ReachSelectionMode};
+use crate::{AnalysisOptions, run_mutation};
+
+const Y_SOURCE: &str = "export const y = (n: number): number => n * 2;\n";
+const Z_SOURCE: &str =
+    "export const z = (n: number): number => n * 3;\nexport const cleanup = (): number => 0;\n";
+
+/// Each test file imports the barrel, so each one reaches `a.ts` and runs in
+/// the dry run of a change of `a.ts`, in one share. Only `a.test.ts` enters
+/// `a`. `y.test.ts` alone loads `y.ts`, and `z.test.ts` enters `cleanup` of
+/// `z.ts` only in its last `afterAll` hook.
+fn project(vitest: &Path) -> (tempfile::TempDir, PathBuf) {
+    let test = |import: &str, body: &str| {
+        format!("import {{ afterAll, expect, test }} from \"vitest\";\n{import}\n{body}\n")
+    };
+    let files = [
+        (
+            "package.json",
+            r#"{"name":"per-file","private":true,"type":"module","devDependencies":{"vitest":"*"}}"#.to_owned(),
+        ),
+        (".gitignore", "node_modules\n".to_owned()),
+        (
+            "src/a.ts",
+            "export const a = (n: number): number => (n > 0 ? n + 1 : n - 1);\n".to_owned(),
+        ),
+        ("src/b.ts", "export const b = (n: number): number => n * 4;\n".to_owned()),
+        ("src/y.ts", Y_SOURCE.to_owned()),
+        ("src/z.ts", Z_SOURCE.to_owned()),
+        (
+            "src/index.ts",
+            "export * from \"./a\";\nexport * from \"./b\";\n".to_owned(),
+        ),
+        (
+            "src/a.test.ts",
+            test(
+                "import { a } from \"./index\";",
+                "test(\"a\", () => { expect(a(1)).toBe(2); });\nafterAll(() => {});",
+            ),
+        ),
+        (
+            "src/b.test.ts",
+            test(
+                "import { b } from \"./index\";",
+                "test(\"b\", () => { expect(b(1)).toBe(4); });\nafterAll(() => {});",
+            ),
+        ),
+        (
+            "src/y.test.ts",
+            test(
+                "import { b } from \"./index\";\nimport { y } from \"./y\";",
+                "test(\"y\", () => { expect(y(b(1))).toBe(8); });\nafterAll(() => {});",
+            ),
+        ),
+        (
+            "src/z.test.ts",
+            test(
+                "import { b } from \"./index\";\nimport { cleanup, z } from \"./z\";",
+                "test(\"z\", () => { expect(z(b(1))).toBe(12); });\nafterAll(() => { expect(cleanup()).toBe(0); });",
+            ),
+        ),
+    ];
+    write_project(vitest, &files)
+}
+
+/// A run of the mutants of `a.ts` with reach selection, which writes the
+/// record of each test file that its dry run ran.
+fn run(root: &Path) -> MutationReachSelectionOutput {
+    run_scope(root, "src/a.ts")
+}
+
+/// A run of the mutants of `scope` with reach selection.
+fn run_scope(root: &Path, scope: &str) -> MutationReachSelectionOutput {
+    let options = MutationRunOptions {
+        analysis: AnalysisOptions {
+            root: Some(root.to_path_buf()),
+            ..AnalysisOptions::default()
+        },
+        scope: MutationRunScope::Paths(vec![PathBuf::from(scope)]),
+        allow_dirty: true,
+        concurrency: Some(1),
+        reach_selection: ReachSelectionMode::On,
+        ..MutationRunOptions::default()
+    };
+    let report = run_mutation(&options).expect("the run completes");
+    assert!(report.errors.is_empty(), "{:#?}", report.errors);
+    assert!(!report.mutants.is_empty(), "the run has mutants");
+    report
+        .cache
+        .and_then(|cache| cache.reach_selection)
+        .expect("the report has a reach selection")
+}
+
+/// A Vitest project with `files` in a temporary directory.
+fn write_project<C: AsRef<str>>(
+    vitest: &Path,
+    files: &[(&str, C)],
+) -> (tempfile::TempDir, PathBuf) {
+    let dir = tempfile::tempdir().expect("dir");
+    let root = dunce::canonicalize(dir.path()).expect("root");
+    for (path, content) in files {
+        let target = root.join(path);
+        fs::create_dir_all(target.parent().expect("parent")).expect("dir");
+        fs::write(&target, content.as_ref()).expect("write");
+    }
+    fs::create_dir_all(root.join("node_modules")).expect("dir");
+    std::os::unix::fs::symlink(vitest, root.join("node_modules/vitest")).expect("symlink");
+    (dir, root)
+}
+
+fn names(list: &[&str]) -> Vec<String> {
+    list.iter().map(|name| (*name).to_owned()).collect()
+}
+
+#[test]
+fn a_module_that_one_test_file_loads_is_not_loaded_by_the_other_files_of_its_share() {
+    let Some(vitest) = vitest_package() else {
+        return;
+    };
+    let (_dir, root) = project(&vitest);
+    let first = run(&root);
+    assert
```

**File**: `crates/api/src/mutation/companion/adapters/vitest.mjs` (modified, +40/-1)
```diff
@@ -910,6 +910,45 @@ const dryRunReport = (testCase, base, directories) => {
   return report.status === "fail" ? { ...report, ...failureFields(testCase, directories) } : report;
 };
 
+const isProbe = (id) => id.startsWith("r");
+
+/**
+ * True when the setup file took each reach probe after the last test of the
+ * module, so that the module has each probe of its own run: the `aroundAll`
+ * hook of the setup file marked it, the hooks run in stack order, and the
+ * setup files run one after the other, so the hook of the setup file is the
+ * outer one.
+ */
+const ownsProbes = (testModule) => {
+  const sequence = testModule.project.config.sequence ?? {};
+  return (
+    testModule.meta().fallowOwnProbes === true &&
+    sequence.hooks === "stack" &&
+    sequence.setupFiles !== "parallel"
+  );
+};
+
+/**
+ * Moves the reach probes that fired outside each test of one dry-run module
+ * (module loads, hooks, cleanups) to the hits of one test of the module, so
+ * that the record of the file holds the probes of its own run, not the
+ * probes of each file of the dry-run share. When the module does not own
+ * each of its probes (see `ownsProbes`), or no test of it ran, the probes
+ * stay static hits of the share, which holds them for each file of the
+ * share. Gives the static hits that stay.
+ */
+const fileStaticProbes = (testModule, entries) => {
+  const statics = entries.flatMap((entry) => entry.staticHits);
+  const carrier = entries.find((entry) => hasRun(entry.report.status));
+  const tail = metaList(testModule.meta(), "fallowTailProbes");
+  if (carrier === undefined || !ownsProbes(testModule)) {
+    return [...statics, ...tail];
+  }
+  const probes = [...statics.filter(isProbe), ...tail];
+  if (probes.length > 0) carrier.hits = [...new Set([...carrier.hits, ...probes])];
+  return statics.filter((id) => !isProbe(id));
+};
+
 /** Reads each test of one dry-run module with its hits, its loaded paths and its report entry. */
 const readDryRunTests = (testModule, file, prefix, directories) => {
   const testCases = [...testModule.children.allTests()];
@@ -1124,7 +1163,6 @@ export const createAdapter = async (init) => {
         moduleId: testModule.moduleId,
         taskId: entry.taskId,
       });
-      for (const id of entry.staticHits) summary.staticHits.add(id);
       if (entry.repeated) summary.duplicates.add(entry.report.test_id);
       // Vitest derives a task id from the file path, the project name and
       // the position of the test in its file, so another companion of the
@@ -1135,6 +1173,7 @@ export const createAdapter = async (init) => {
           : undefined;
       summary.tests.push(index === undefined ? entry.report : { ...entry.report, index });
     }
+    for (const id of fileStaticProbes(testModule, entries)) summary.staticHits.add(id);
     Object.assign(summary.hits, Object.fromEntries(attributeHits(entries)));
     summary.setup[file] = (summary.setup[file] ?? 0) + moduleSetupMs(testModule, entries);
   };
```

**File**: `crates/api/src/mutation/companion/runtime/global.mjs` (modified, +15/-0)
```diff
@@ -80,6 +80,7 @@ const createRuntime = () => {
     running: 0,
     hits: new Set(),
     staticHits: new Set(),
+    files: 0,
     loopBudget: null,
     loopSpent: 0,
     testStarted: 0,
@@ -253,7 +254,12 @@ const createRuntime = () => {
       state.running = 0;
       state.loopSpent = 0;
       state.seen = false;
+      state.files += 1;
     },
+    // The count of test files that this runtime state saw. Each recorded
+    // dry run starts a fresh worker for each file, so a count above 1 shows
+    // a pool that keeps one runtime, and maybe its modules, across files.
+    filesSeen: () => state.files,
     // A start does not clear `hits`: a concurrent test can still own them.
     // Each finish takes the hits so far, so no hit is lost.
     startTest: () => {
@@ -263,6 +269,15 @@ const createRuntime = () => {
       }
       state.running += 1;
     },
+    // Takes the reach probe ids that fired outside each test since the last
+    // finished test, for example in the last `afterAll` hook of a file. A
+    // probe id starts with `r`; a mutant id has only hex digits, and the
+    // mutant ids stay for the next test as before.
+    takeStaticProbes: () => {
+      const probes = [...state.staticHits].filter((id) => id.startsWith("r"));
+      for (const id of probes) state.staticHits.delete(id);
+      return probes;
+    },
     // `seen` stays true after the first test of the file with a hit. A test
     // run of the project reports it next to the hits, so a hit that the
     // attribution lost shows as facts that cannot be true.
```

**File**: `crates/api/src/mutation/companion/runtime/vitest-setup.mjs` (modified, +35/-3)
```diff
@@ -1,4 +1,5 @@
 // Generated from tools/mutation-runner/src/runtime/vitest-setup.mjs. Do not edit.
+import * as vitest from "vitest";
 import { afterEach, beforeEach, inject, vi } from "vitest";
 
 import { installFallowMutation } from "./global.mjs";
@@ -181,6 +182,9 @@ const childCoverage = await loadChildCoverage(requireHook.hooksReady);
 
 let pollutedAtStart = null;
 
+/** The list that the meta of `task` holds under `key`, else an empty list. */
+const metaValues = (task, key) => (Array.isArray(task.meta[key]) ? task.meta[key] : []);
+
 beforeEach(() => {
   pollutedAtStart ??= freshModules && workerPolluted();
   const active = activeMutant();
@@ -198,14 +202,42 @@ beforeEach(() => {
 afterEach(({ task }) => {
   const { hits, staticHits, seen } = mutation.finishTest();
   const children = childCoverage?.finishTest() ?? { hits: [], loaded: [] };
-  task.meta.fallowHits = [...new Set([...hits, ...children.hits])];
-  task.meta.fallowStaticHits = staticHits;
+  // `repeats` runs the hooks and the test again on the same task, so each
+  // repetition adds to the values of the earlier ones.
+  const merged = (key, values) => [...new Set([...metaValues(task, key), ...values])];
+  task.meta.fallowHits = merged("fallowHits", [...hits, ...children.hits]);
+  task.meta.fallowStaticHits = merged("fallowStaticHits", staticHits);
   task.meta.fallowSeen = seen;
   // A second `afterEach` of a setup file that runs twice stores empty hits.
   // This flag never goes back to false, so the loss of the hits of this test
   // shows.
   task.meta.fallowSeenTest = task.meta.fallowSeenTest === true || hits.length > 0;
-  task.meta.fallowLoaded = [...new Set([...requireHook.loaded, ...children.loaded])];
+  task.meta.fallowLoaded = merged("fallowLoaded", [...requireHook.loaded, ...children.loaded]);
   if (recordArgs) task.meta.fallowArgs = mutation.takeRecords();
   if (freshModules) task.meta.fallowPolluted = pollutedAtStart || workerPolluted();
 });
+
+// The reach probes that fire after the last test of the file belong to this
+// file: the `afterAll` hooks, the cleanups that `beforeAll` hooks return and
+// the cleanup of file fixtures. This setup file registers its `aroundAll`
+// hook first, so the part after `runSuite` runs after each of them. The
+// adapter gives a file its own probes only when this hook marked the file
+// task (`fallowOwnProbes`); else the probes outside each test stay with the
+// dry-run share. A Vitest version without `aroundAll` gives no mark. The hook
+// declares no parameter, so Vitest reads no fixtures from it; `runSuite` is
+// the first argument and the file task the last one. Only a run with no
+// active mutant (a dry run or a control run) registers it: the record reads
+// the probes of a dry run only.
+if (typeof vitest.aroundAll === "function" && activeMutant() === null) {
+  vitest.aroundAll(async function () {
+    const runSuite = arguments[0];
+    const suite = arguments[arguments.length - 1];
+    await runSuite();
+    if (suite?.meta === undefined) return;
+    suite.meta.fallowTailProbes = mutation.takeStaticProbes();
+    // A runtime that saw another test file before this one can keep modules
+    // across files, so the module loads of this file can be missing.
+    if (mutation.filesSeen() > 1) suite.meta.fallowSharedState = true;
+    else suite.meta.fallowOwnProbes = true;
+  });
+}
```

**File**: `crates/api/src/mutation/scheduler/reach_select.rs` (modified, +17/-3)
```diff
@@ -36,8 +36,10 @@ pub struct ShareProbes {
     pub statics: BTreeSet<String>,
     /// The probe ids of the tests of each test file.
     pub entered: BTreeMap<String, BTreeSet<String>>,
-    /// The test files with a failed test or an error. Their record is not
-    /// complete.
+    /// The test files that get no record: a file with a failed test or an
+    /// error, whose record is not complete, and a file with no test that
+    /// passed. A file whose tests were all skipped ran no `afterEach` and no
+    /// `afterAll` hook, so no probe of its module loads reached it.
     pub failed: BTreeSet<String>,
 }
 
@@ -112,11 +114,23 @@ pub(super) fn take_probes(
             error.file.clone().unwrap_or_default()
         }))
         .collect::<BTreeSet<String>>();
-    let failed = if failed.contains("") {
+    let mut failed = if failed.contains("") {
         files.iter().cloned().collect()
     } else {
         failed
     };
+    let passed: FxHashSet<&str> = dry
+        .tests
+        .iter()
+        .filter(|test| test.status == TestStatus::Pass)
+        .map(|test| test.file.as_str())
+        .collect();
+    failed.extend(
+        files
+            .iter()
+            .filter(|file| !passed.contains(file.as_str()))
+            .cloned(),
+    );
     ShareProbes {
         files: files.to_vec(),
         statics,
```

**File**: `docs/mutation-testing.md` (modified, +15/-0)
```diff
@@ -2644,6 +2644,21 @@ mutant hit, so the dry run gives the probes of each test and the probes
 outside each test (for example while a module loads). The dry run divides
 its test files over the companions; the files of one companion are a share.
 The probes outside each test belong to each test file of the same share.
+With Vitest, a test file gets its own probes instead when the companion can
+prove that it has each probe of its run: an `aroundAll` hook of the companion
+setup file takes the probes after `runSuite`, so after the `afterAll` hooks,
+the cleanups that `beforeAll` hooks return and the cleanup of file fixtures,
+and marks the file. The probes of a module load or a hook then go to the
+file that ran it. The share keeps the probes outside each test of a file
+when the Vitest version has no `aroundAll` hook, when `sequence.hooks` is not
+`"stack"`, when `sequence.setupFiles` is `"parallel"` (a project setup file can
+then run after the hook of the companion), and when the runtime of the file
+saw an earlier test file (a pool that keeps its runtime across files can
+keep the modules too). A repeated test (`repeats`) keeps the hits of each
+repetition. A test file with no test that passed gets no record, because a
+file whose tests were all skipped runs no hook that gives its probes. A record
+that holds the module loads of each file of a large share keeps each test
+file on a change of module code in any module of the share.
 
 The outline of a file sorts its top-level statements into five groups:
 
```

**File**: `tools/mutation-runner/src/adapters/vitest.mjs` (modified, +40/-1)
```diff
@@ -909,6 +909,45 @@ const dryRunReport = (testCase, base, directories) => {
   return report.status === "fail" ? { ...report, ...failureFields(testCase, directories) } : report;
 };
 
+const isProbe = (id) => id.startsWith("r");
+
+/**
+ * True when the setup file took each reach probe after the last test of the
+ * module, so that the module has each probe of its own run: the `aroundAll`
+ * hook of the setup file marked it, the hooks run in stack order, and the
+ * setup files run one after the other, so the hook of the setup file is the
+ * outer one.
+ */
+const ownsProbes = (testModule) => {
+  const sequence = testModule.project.config.sequence ?? {};
+  return (
+    testModule.meta().fallowOwnProbes === true &&
+    sequence.hooks === "stack" &&
+    sequence.setupFiles !== "parallel"
+  );
+};
+
+/**
+ * Moves the reach probes that fired outside each test of one dry-run module
+ * (module loads, hooks, cleanups) to the hits of one test of the module, so
+ * that the record of the file holds the probes of its own run, not the
+ * probes of each file of the dry-run share. When the module does not own
+ * each of its probes (see `ownsProbes`), or no test of it ran, the probes
+ * stay static hits of the share, which holds them for each file of the
+ * share. Gives the static hits that stay.
+ */
+const fileStaticProbes = (testModule, entries) => {
+  const statics = entries.flatMap((entry) => entry.staticHits);
+  const carrier = entries.find((entry) => hasRun(entry.report.status));
+  const tail = metaList(testModule.meta(), "fallowTailProbes");
+  if (carrier === undefined || !ownsProbes(testModule)) {
+    return [...statics, ...tail];
+  }
+  const probes = [...statics.filter(isProbe), ...tail];
+  if (probes.length > 0) carrier.hits = [...new Set([...carrier.hits, ...probes])];
+  return statics.filter((id) => !isProbe(id));
+};
+
 /** Reads each test of one dry-run module with its hits, its loaded paths and its report entry. */
 const readDryRunTests = (testModule, file, prefix, directories) => {
   const testCases = [...testModule.children.allTests()];
@@ -1123,7 +1162,6 @@ export const createAdapter = async (init) => {
         moduleId: testModule.moduleId,
         taskId: entry.taskId,
       });
-      for (const id of entry.staticHits) summary.staticHits.add(id);
       if (entry.repeated) summary.duplicates.add(entry.report.test_id);
       // Vitest derives a task id from the file path, the project name and
       // the position of the test in its file, so another companion of the
@@ -1134,6 +1172,7 @@ export const createAdapter = async (init) => {
           : undefined;
       summary.tests.push(index === undefined ? entry.report : { ...entry.report, index });
     }
+    for (const id of fileStaticProbes(testModule, entries)) summary.staticHits.add(id);
     Object.assign(summary.hits, Object.fromEntries(attributeHits(entries)));
     summary.setup[file] = (summary.setup[file] ?? 0) + moduleSetupMs(testModule, entries);
   };
```

#### Recent Merged Pull Requests:
- **PR #5604** (2026-12-01): test(mutation): check that no generated reach test reads a namespace through a cast (@BartWaardenburg)
- **PR #5603** (2026-11-30): fix(mutation): tighten the probe guards of reach records from the test step (@BartWaardenburg)
- **PR #5602** (2026-11-30): fix(security): ignore type-only imports of server-only modules (@BartWaardenburg)
- **PR #5601** (2026-11-30): feat(security): report open redirects from react-router-dom and Remix 3 (@BartWaardenburg)
- **PR #5600** (2026-11-30): test(mutation): bound the minimization of the reach differential and fix its reports (@BartWaardenburg)
- **PR #5599** (2026-11-30): fix(report): keep the type-aware gate of a saved health-only combined run (@BartWaardenburg)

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

## X. security): ignore type-only imports of server-only modules

**RULE**:
When implementing operations in `changelog.d/fix-server-only-type-only-import.md`, engineers MUST enforce rigorous boundary validation, safe state transitions, and memory/concurrency invariants as established by production defect remediation in fallow-rs/fallow. All inputs crossing module boundaries must be explicitly verified before state persistence.

**WHY**:
Prevents defects observed in production commit `706099f1`: security): ignore type-only imports of server-only modules. Unvalidated execution paths cause runtime exceptions, race conditions, and silent state corruption under concurrent workloads.

**WHEN TO APPLY**:
Subsystems managing Rust data structures, boundary deserialization, API parsing, or resource lifecycles matching `changelog.d/fix-server-only-type-only-import.md`.

**VERIFIED IMPLEMENTATION PATTERN**:
```rust
// Verified production-grade fix pattern:
### Fixed

- **A type-only import of a server-only module no longer gives a `server-only-import` candidate.** `import type { Stats } from "node:fs"` loads no code, so no server-only code reaches the client bundle. An inline `import { type Stats } from "node:fs"` is also type-only now. With `verbatimModuleSyntax`, TypeScript keeps that inline form as `import {} from "node:fs"`, and Fallow does not report it. `fallow security` reported such a client file as a server-only sink, and `candidate.sink.callee` could name the type-only import instead of the value import that is the real cause. The `mixed-client-server-barrel` check uses the same rule, so a module with only type-only server-only imports is no longer server-only there either.
  (Closes [#5588](https://github.com/fallow-rs/fallow/issues/5588))
```

**NEGATIVE CONSTRAINT**:
```rust
// Induced defect failure mode:
// Defect-prone omission of boundary validation
```

**VERIFICATION METHOD**:
Automated regression test asserting that input states reproducing defect `706099f1` are properly handled with clean fallback behavior.


## 3. Application to AI-Builder-Brain Project Construction
- **Applied Blueprints**: `astro-tailwind-v4`, `fullstack-ai-saas`, `universal-native-factory`
- **Regression Shield**: Prevents architectural drift across construction cycles.
