# Domain K — Quality & Verification Intelligence: Quality & Verification Intelligence: fallow-rs-fallow-learnings Core Invariants

<!-- PROVENANCE_START
{
  "source_repository": "fallow-rs-fallow-learnings",
  "source_url": "unknown",
  "source_version": "HEAD",
  "license": "Open-Source",
  "timestamp": "2026-11-30T00:28:26.185Z",
  "ai_provider": "universal-multi-artifact-distributor",
  "generator_version": "2.0.0-universal",
  "learning_id": "LEARN-EVO-fallow-rs-fallow-learnings",
  "canonical_classification": "domain_intelligence"
}
PROVENANCE_END -->
> **Provenance**: Harvested from [fallow-rs-fallow-learnings](unknown) (Revision: `HEAD`).  
> **License**: Open-Source | **Timestamp**: `2026-11-30T00:28:26.185Z`  
> **Learning ID**: `LEARN-EVO-fallow-rs-fallow-learnings`


## 1. Domain Taxonomy & Context
- **Canonical Domain**: Domain K (Quality & Verification Intelligence)
- **Secondary Corroborating Domains**: G (Architecture Intelligence), H (Technical Construction Intelligence), A (Human & Need Intelligence), M (Feedback & Evolution Intelligence), I (Content & Information Intelligence), D (Research & Knowledge Intelligence), J (Search & Distribution Intelligence), F (Design Intelligence)
- **Confidence Rating**: 80%

## 2. Core Domain Invariants & Discovered Laws
The following architectural invariants have been empirically discovered and recorded from fallow-rs-fallow-learnings:

> **Canonical Learning Artifact**: `07_PROJECT_LEARNING/fallow-rs-fallow-learnings.md`  
> **Source**: github ([https://github.com/fallow-rs/fallow](https://github.com/fallow-rs/fallow))  
> **Source Version**: `0c0dee79`  
> **License**: MIT  
> **Synthesized By**: zero-clone-structural-synthesizer  
> **Timestamp**: 2026-11-30T00:28:10.916Z  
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
> **Harvest Timestamp**: 2026-11-30T00:28:10.910Z  
> **Compliance State**: Free Tier Guaranteed | Strict Rate-Limit Backoff Honored  

---

## 1. Context & Architectural Overview
- **Repository / Resource**: `fallow-rs/fallow`
- **Description**: Codebase intelligence for TypeScript and JavaScript. Health, complexity hotspots, duplication, architecture boundaries, circular dependencies, design-system drift, and unused code, from one graph. CLI, GitHub Action, LSP, MCP, and VS Code. Rust, MIT licensed.
- **Primary Language / Ecosystem**: Rust
- **Discovered Manifests / Configurations**: package.json, Cargo.toml, README.md, Dockerfile
- **Stars / Engagement**: 5430 stars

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
- **Issue #5515** (2026-11-29): **Mutation journal: a run can append to the journal of another run**
  *Symptoms*: `write_start` (`crates/api/src/mutation/journal/mod.rs`) writes the header to a temp file, renames it to `journal.jsonl`, and then opens `journal.jsonl` again to append. When a second run renames its own temp file over the same name between these two steps, the first run appends its results to the journal of the second run. The journal of the first run is then gone.  No wrong result follows: `resumed()` compares the key of each line. But `--resume` of the first run finds a header of another run and refuses or starts over, and the second run's `remove_owned` later deletes the lines of the first run.  Possible fix: keep the handle of the temp file and append through it after the rename, so the run always writes to the file that holds its own header.

- **Issue #5514** (2026-11-29): **Telemetry: PromptLock stale takeover can give two holders, and the spool drain can send an event twice**
  *Symptoms*: Two low-severity races in the telemetry files.  **PromptLock** (`crates/cli/src/telemetry_prompt.rs`, `take_over_stale`). A claim moves the stale lock away and only then compares the content. With three claims at once: 1. c1 and c2 both see the stale lock. 2. c1 moves it away, removes it, and creates its own lock. 3. c2 moves c1's live lock away, sees other content, and is about to move it back. 4. c3 finds no lock and creates its own. 5. c2 renames c1's lock back over c3's lock. Now c1 and c3 both think they hold the lock.  Harm: two processes can ask for consent at the same time, and the ask count can be lost. Possible fix: use an `flock` lock, as `SpoolLock` does.  **Spool drain** (`crates/cli/src/telemetry_spool_drain.rs`). The drain runs on a detached thread and removes the delivered lines only in the rewrite after all uploads. When the process exits after a successful upload and before the rewrite, the next run sends the same event again. Events carry no id, so the server cannot remove the copy. Possible fix: rewrite the spool after each successful upload, or add an event id.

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

### Incident Patch 1: `ffdec188` (2026-11-29)
**Commit Message**: fix: close crash, signal and race gaps in caches, watch, MCP and fix (#5516)

* fix(audit): check out the keyed base SHA in the fallback snapshot

When another process holds the reusable base snapshot, the audit makes a
one-time snapshot. That snapshot checked out the base ref again, not the
SHA that the cache key holds. A fetch between the two steps moved the
ref, so the audit compared against another commit and saved that result
under the key of the old SHA. Later audits at that SHA then loaded the
wrong base from the cache.

The fallback snapshot now checks out the SHA when the caller has one.

Signed-off-by: Bart Waardenburg <[REDACTED_EMAIL]>

* fix(audit): clear the snapshot readiness mark before a cache removal

The `.sha` sidecar marks a reusable base snapshot as complete. The cache
removal deleted the snapshot directory first and the sidecar after it.
When the directory delete stopped part way (an I/O error, or Ctrl-C
during `fallow audit-cache remove`), the sidecar stayed. The next audit
at the same SHA then reused the partial snapshot, so base files were
missing and inherited findings showed as new.

The removal now deletes the sidecar first, as a rebuild already does.



**File**: `changelog.d/fix-model-checked-state-machines.md` (added, +10/-0)
```diff
@@ -0,0 +1,10 @@
+### Fixed
+
+- **`fallow audit` no longer compares against a wrong base commit when another audit holds the base snapshot.** The one-time snapshot of that case checked out the base ref again, not the SHA of the cache key. A fetch between the two steps gave a snapshot of another commit, and the cache then kept that result under the old SHA. The snapshot now checks out the SHA.
+- **`fallow audit` no longer reuses a base snapshot that a cache removal left half deleted.** The removal now deletes the readiness mark of the snapshot first, so a removal that stops part way leaves an entry that the next audit builds again.
+- **`fallow watch` runs again after the kernel drops file events.** An event queue overflow, for example during a large `git checkout` or `npm install`, gave one rescan event without paths, and the watch kept the old results. A rescan event now starts an analysis.
+- **`fallow watch` runs again when a nested `.gitignore` or `.git/info/exclude` changes.** Discovery reads these files, but the watch reacted only to the root `.gitignore`.
+- **The MCP server no longer leaves a CLI process running after the client disconnects.** The server now ends the process tree of each call that it drops before the call ends.
+- **`fallow mutation --resume` no longer runs a mutant again that no target killed in the target-first mode.** The journal stores that result as final, and the resume now reads it.
+- **A baseline save no longer leaves a cut file for a reader or after Ctrl-C.** Each `--save-baseline` write and the `regression.baseline` update of the config file now write a complete temp file and rename it into place. Before, a run that read the file during the save could stop with a parse error, and Ctrl-C could leave a cut baseline or a cut config file.
+- **Ctrl-C during `fallow fix` no longer leaves temp files in the project.** The signal cleanup now deletes the staged temp files that the fix did not rename into place yet.
```

**File**: `crates/api/src/mutation/journal/mod.rs` (modified, +6/-3)
```diff
@@ -10,8 +10,8 @@
 //! each line with one write call and flushes it to disk. A read ignores a
 //! line that does not parse, for example a last line that an interrupt cut.
 //!
-//! Only a `killed` result and a `survived` result that a retry confirmed are
-//! final. A run without `--resume` starts a new journal. A run with
+//! Only a `killed` result, a `survived` result that a retry confirmed, and a
+//! `not_killed_by_target` result of the target-first mode are final. A run without `--resume` starts a new journal. A run with
 //! `--resume` keeps the valid lines of a matching journal and appends to
 //! them. The journal does not depend on `--no-cache`.
 
@@ -196,7 +196,10 @@ struct Line {
 
 /// True for a status that the journal keeps as final.
 const fn is_final(status: MutantStatus) -> bool {
-    matches!(status, MutantStatus::Killed | MutantStatus::Survived)
+    matches!(
+        status,
+        MutantStatus::Killed | MutantStatus::Survived | MutantStatus::NotKilledByTarget
+    )
 }
 
 /// A journal whose header does not match the current run.
```

**File**: `crates/api/src/mutation/journal/tests.rs` (modified, +24/-0)
```diff
@@ -398,3 +398,27 @@ fn the_default_retry_scope_keeps_the_header_line() {
     .unwrap();
     assert!(narrow.contains(r#""retry_scope":"covering""#), "{narrow}");
 }
+
+/// In the target-first mode, a mutant that no target kills is final: the
+/// scheduler journals it and the result cache stores it. A resume must not
+/// run it again.
+#[test]
+fn a_resume_keeps_a_mutant_that_no_target_kills() {
+    let dir = tempfile::tempdir().unwrap();
+    let first = open(dir.path(), &header(), false).unwrap();
+    let not_killed = CachedResult {
+        status: MutantStatus::NotKilledByTarget,
+        killing_tests: Vec::new(),
+        kill_matrix_complete: false,
+        killed_by: None,
+        duration_ms: Some(7),
+    };
+    first.journal.append("m1", "targets-first:k1", &not_killed);
+    drop(first);
+
+    let resumed = open(dir.path(), &header(), true).unwrap();
+    assert_eq!(
+        resumed.journal.resumed("m1", "targets-first:k1"),
+        Some(not_killed)
+    );
+}
```

**File**: `crates/cli/src/base_worktree.rs` (modified, +7/-2)
```diff
@@ -68,10 +68,12 @@ impl BaseWorktree {
         }
         let path = non_reusable_worktree_path()?;
         let mut guard = WorktreeCleanupGuard::new(repo_root, &path);
+        // The caller keys its cache on `base_sha`. The ref can move after the
+        // SHA was resolved, so check out the SHA when there is one.
         if let Err(error) = fallow_engine::repo_refs::create_detached_base_worktree(
             repo_root,
             guard.path(),
-            base_ref,
+            base_sha.unwrap_or(base_ref),
         ) {
             tracing::debug!(
                 base_ref,
@@ -1700,11 +1702,14 @@ fn path_entry_exists(path: &Path) -> bool {
 fn remove_reusable_cache_entry_locked(repo_root: &Path, path: &Path) -> std::io::Result<bool> {
     let existed = reusable_cache_entry_exists(path);
     ensure_cache_entry_is_owned(path)?;
+    // The `.sha` sidecar marks the directory as a complete snapshot. Remove
+    // it first, so a removal that stops part way through the directory
+    // leaves an entry that the next audit rebuilds instead of reusing.
+    remove_file_if_exists(&reusable_worktree_sha_path(path))?;
     if trusted_base_worktree_admin_dir(repo_root, path).is_some() {
         deregister_base_worktree(repo_root, path)?;
     }
     remove_dir_if_exists(path)?;
-    remove_file_if_exists(&reusable_worktree_sha_path(path))?;
     remove_file_if_exists(&reusable_worktree_last_used_path(path))?;
     Ok(existed)
 }
```

**File**: `crates/cli/src/base_worktree_cleanup_tests.rs` (modified, +100/-0)
```diff
@@ -329,3 +329,103 @@ fn remove_lock_file_keeps_a_lock_file_that_replaced_the_held_one() {
         "only the held inode may be unlinked, never a newer lock file",
     );
 }
+
+fn commit_file(repo: &Path, name: &str, body: &str) -> String {
+    let file = repo.join(name);
+    std::fs::create_dir_all(file.parent().unwrap()).unwrap();
+    std::fs::write(&file, body).unwrap();
+    git(repo, &["add", "."]);
+    git(
+        repo,
+        &[
+            "-c",
+            "user.name=Test",
+            "-c",
+            "user.email=test@example.com",
+            "-c",
+            "commit.gpgsign=false",
+            "commit",
+            "--quiet",
+            "-m",
+            name,
+        ],
+    );
+    fallow_engine::repo_refs::head_sha(repo)
+        .unwrap()
+        .expect("the commit is HEAD")
+}
+
+/// The audit cache key holds the SHA that the base ref named when the key
+/// was computed. When another process holds the reusable snapshot, the
+/// fallback snapshot must check out that SHA, not the ref again, because the
+/// ref can move in between and the result is cached under the key.
+#[test]
+fn fallback_snapshot_checks_out_the_requested_sha_when_the_ref_moved() {
+    let tmp = tempfile::TempDir::new().unwrap();
+    let repo = init_repo(tmp.path());
+    let base_sha = commit_file(&repo, "src/old.ts", "export const old = 1;\n");
+    let moved_sha = commit_file(&repo, "src/new.ts", "export const moved = 2;\n");
+    assert_ne!(base_sha, moved_sha);
+
+    let reusable = reusable_audit_worktree_path(&repo);
+    ensure_snapshot_dir().unwrap();
+    let held = ReusableWorktreeLock::try_acquire(&reusable, "test")
+        .expect("the test holds the reusable snapshot lock");
+
+    let worktree = BaseWorktree::create(&repo, "HEAD", Some(&base_sha), &[])
+        .expect("the fallback snapshot is created");
+    assert_ne!(worktree.path(), reusable.as_path());
+    assert!(
+        worktree.path().join("src/old.ts").is_file(),
+        "the snapshot holds the files of the requested SHA",
+    );
+    assert!(
+        !worktree.path().join("src/new.ts").exists(),
+        "the snapshot must not hold files of the commit that the ref moved to",
+    );
+    drop(worktree);
+    drop(held);
+}
+
+/// A removal that stops inside the directory delete (an I/O error, or an
+/// interrupt) must not leave a readiness sidecar that names the partial
+/// directory as a complete snapshot.
+#[cfg(unix)]
+#[test]
+fn failed_cache_removal_does_not_leave_the_snapshot_ready() {
+    use std::os::unix::fs::PermissionsExt as _;
+
+    let tmp = tempfile::TempDir::new().unwrap();
+    let repo = init_repo(tmp.path());
+    let base_sha = commit_file(&repo, "pkg/index.ts", "export const a = 1;\n");
+
+    let worktree = BaseWorktree::create(&repo, "HEAD", Some(&base_sha), &[])
+        .expect("the reusable snapshot is created");
+    let path = worktree.path().to_path_buf();
+    drop(worktree);
+    let identity = reusable_snapshot_identity(&repo, &base_sha);
+    assert!(reusable_audit_worktree_is_ready(&path, &identity));
+
+    let locked_dir = path.join("pkg");
+    std::fs::set_permissions(&locked_dir, std::fs::Permissions::from_mode(0o555)).unwrap();
+    let probe = locked_dir.join(".probe");
+    if std::fs::write(&probe, "").is_ok() {
+        // The test runs with rights that ignore directory modes.
+        let _ = std::fs::remove_file(&probe);
+        std::fs::set_permissions(&locked_dir, std::fs::Permissions::from_mode(0o755)).unwrap();
+        let _ = remove_reusable_cache_entry_locked(&repo, &path);
+        return;
+    }
+
+    let held = ReusableWorktreeLock::try_acquire(&path, "test").unwrap();
+    let removal = remove_reusable_cache_entry_locked(&repo, &path);
+    drop(held);
+    std::fs::set_permissions(&locked_dir, std::fs::Permissions::from_mode(0o755)).unwrap();
+
+    assert!(removal.is_err(), "the directory delete fails in this test");
+    assert!(
+        !reusable_audit_worktree_is_ready(&path, &identity),
+        "a partly removed snapshot must not count as ready",
+    );
+    remove_reusable_cache_entry_locked(&repo, &path).unwrap();
+}
```

**File**: `crates/cli/src/check/baseline_save.rs` (modified, +1/-1)
```diff
@@ -24,7 +24,7 @@ pub(super) fn save_baseline_file(
     let mut json = serde_json::to_string_pretty(&baseline_data)
         .map_err(|e| emit_input_error(&format!("failed to serialize baseline: {e}"), io.output))?;
     json.push('\n');
-    match fallow_engine::write_guard::write_file(
+    match fallow_engine::write_guard::replace_file(
         baseline_path,
         json.as_bytes(),
         fallow_engine::write_guard::WriteTarget::Path,
```

**File**: `crates/cli/src/dupes.rs` (modified, +1/-1)
```diff
@@ -608,7 +608,7 @@ fn save_duplication_baseline(
         return Err(emit_input_error(&refusal, opts.output));
     }
     let json = serialize_duplication_baseline(report, config, opts.output)?;
-    match fallow_engine::write_guard::write_file(
+    match fallow_engine::write_guard::replace_file(
         path,
         json.as_bytes(),
         fallow_engine::write_guard::WriteTarget::Path,
```

**File**: `crates/cli/src/fix/plan.rs` (modified, +94/-1)
```diff
@@ -434,6 +434,46 @@ struct StagedEntry {
     resolved: PathBuf,
     expected: ExpectedTargetState,
     base: Option<PathBuf>,
+    #[cfg_attr(
+        not(test),
+        expect(dead_code, reason = "held for its Drop; only tests read the id")
+    )]
+    cleanup: SignalCleanup,
+}
+
+/// The registration of a staged temp file with the signal cleanup. A signal
+/// ends fallow with `exit`, so the `NamedTempFile` destructor does not run,
+/// and the temp file would stay in the project. The registration ends when
+/// the entry drops: after the rename, or after the temp file was removed.
+struct SignalCleanup(u64);
+
+impl Drop for SignalCleanup {
+    fn drop(&mut self) {
+        fallow_process::deregister_cleanup_paths(self.0);
+    }
+}
+
+/// Create a private temp file in `dir`, registered with the signal cleanup.
+/// The short fixed name works for a target with the longest file name.
+fn create_staging_file(dir: &Path) -> std::io::Result<(NamedTempFile, SignalCleanup)> {
+    static SEQUENCE: std::sync::atomic::AtomicU64 = std::sync::atomic::AtomicU64::new(0);
+    let sequence = SEQUENCE.fetch_add(1, std::sync::atomic::Ordering::Relaxed);
+    let path = dir.join(format!(".fallow-fix-{}-{sequence}.tmp", std::process::id()));
+    let (file, id) = fallow_process::create_cleanup_paths(vec![path.clone()], || {
+        let mut options = std::fs::OpenOptions::new();
+        options.write(true).create_new(true);
+        // The new content is readable by the owner only until the rename,
+        // as with `NamedTempFile`. `preserve_target_mode` then copies the
+        // mode of an existing target.
+        #[cfg(unix)]
+        {
+            use std::os::unix::fs::OpenOptionsExt as _;
+            options.mode(0o600);
+        }
+        options.open(&path)
+    })?;
+    let handle = NamedTempFile::from_parts(file, tempfile::TempPath::try_from_path(path)?);
+    Ok((handle, SignalCleanup(id)))
 }
 
 fn stage_one(
@@ -453,7 +493,8 @@ fn stage_one(
             ),
         )
     })?;
-    let mut handle = NamedTempFile::new_in(dir).map_err(|error| (target.clone(), error))?;
+    let (mut handle, cleanup) =
+        create_staging_file(dir).map_err(|error| (target.clone(), error))?;
     use std::io::Write;
     handle
         .write_all(&entry.content)
@@ -469,6 +510,7 @@ fn stage_one(
         resolved,
         expected: entry.expected,
         base: entry.base,
+        cleanup,
     })
 }
 
@@ -709,6 +751,57 @@ mod tests {
 
     use super::*;
 
+    /// A signal ends fallow without destructors, so each staged temp file
+    /// must be known to the signal cleanup until the rename moves it into
+    /// place. Else Ctrl-C during a fix leaves temp files in the project.
+    #[test]
+    fn a_staged_temp_file_is_registered_for_the_signal_cleanup_until_it_drops() {
+        let dir = tempfile::tempdir().unwrap();
+        let root = std::fs::canonicalize(dir.path()).unwrap();
+        let target = root.join("a.txt");
+        let stage = stage_one(
+            &root,
+            PlannedWrite {
+                path: target,
+                content: b"new".to_vec(),
+                expected: ExpectedTargetState::Missing,
+                base: None,
+            },
+        )
+        .unwrap();
+        let id = stage.cleanup.0;
+        let temp = stage.handle.path().to_path_buf();
+        assert!(temp.is_file());
+        #[cfg(unix)]
+        {
+            use std::os::unix::fs::PermissionsExt as _;
+            let mode = std::fs::metadata(&temp).unwrap().permissions().mode() & 0o777;
+            assert_eq!(
+                mode, 0o600,
+                "the staged content is private until the rename"
+            );
+        }
+        assert!(fallow_process::is_cleanup_registered(id));
+        drop(stage);
+        assert!(!temp.exists());
+        assert!(!fallow_process::is_cleanup_registered(id));
+    }
+
+    /// A file system limits a name to 255 bytes. The temp name must not
+    /// grow with the name of the target.
+    #[cfg(unix)]
+    #[test]
+    fn commit_writes_a_target_with_a_name_at_the_length_limit() {
+        let dir = tempfile::tempdir().unwrap();
+        let target = dir.path().join(format!("{}.ts", "a".repeat(250)));
+        std::fs::write(&target, "old").unwrap();
+        let mut plan = FixPlan::for_root(dir.path()).unwrap();
+        plan.stage(target.clone(), b"new".to_vec());
+        let outcome = plan.commit();
+        assert!(outcome.failed.is_empty(), "{:?}", outcome.failed);
+        assert_eq!(std::fs::read_to_string(&target).unwrap(), "new");
+    }
+
     #[test]
     fn commit_writes_every_staged_entry() {
         let dir = tempfile::tempdir().unwrap();
```

---

### Incident Patch 2: `798adf7e` (2026-11-29)
**Commit Message**: fix: close LSP, telemetry and mutation journal races (#5521)

* fix(lsp): keep one debounce task behind a long analysis

The debounce task cleared its armed flag before it waited for the
analysis slot. While a run held the slot, each save saw the flag off and
started one more task. Under steady autosave, these tasks grew by about
one per save. When the slot came free, each task started a run at once,
so the debounce had no effect between those runs.

The debounce task now clears the flag only after it holds the slot. An
event before that point is covered by the run of the task. An event after
it arms one new task, which waits for that run. The task also checks the
deadline again when it holds the slot, so an event during the wait still
gets its quiet time.

Closes #5512

Signed-off-by: Bart Waardenburg <[REDACTED_EMAIL]>

* fix(lsp): compare the open generation in document staleness checks

A client starts the version of a document again on each open. When a
user closed, opened and edited a file during a run, the new buffer could
reach the version that the run captured. The staleness check then let the
diagnostics of the disk text reach the edited buffer. The disk-match
record coul

**File**: `changelog.d/fix-state-machine-follow-ups.md` (added, +6/-0)
```diff
@@ -0,0 +1,6 @@
+### Fixed
+
+- **The LSP server no longer queues one analysis per save behind a long run.** Under steady autosave, each save during a run started one more waiting task, and these tasks then ran back to back without the debounce. At most one task now waits, and the debounce applies to it. (Closes [#5512](https://github.com/fallow-rs/fallow/issues/5512))
+- **The LSP server no longer shows old diagnostics on a file that was closed, opened again and edited during a run.** A reopened buffer can reach the version number of the buffer that the run read. The server now counts each open and compares the open count and the version. (Closes [#5513](https://github.com/fallow-rs/fallow/issues/5513))
+- **Two MCP servers no longer ask for telemetry consent at the same time, and a telemetry event is no longer sent twice after an early exit.** The consent claim now uses an OS file lock, and the spool drain removes each event from the spool right after its upload. (Closes [#5514](https://github.com/fallow-rs/fallow/issues/5514))
+- **`fallow mutation` no longer writes its results into the journal of another run.** A run now appends to the file that holds its own header, also when a second run starts at the same moment. (Closes [#5515](https://github.com/fallow-rs/fallow/issues/5515))
```

**File**: `crates/api/src/mutation/journal/mod.rs` (modified, +24/-16)
```diff
@@ -15,7 +15,7 @@
 //! `--resume` keeps the valid lines of a matching journal and appends to
 //! them. The journal does not depend on `--no-cache`.
 
-use std::fs::{File, OpenOptions};
+use std::fs::File;
 use std::io::Write as _;
 use std::path::{Path, PathBuf};
 use std::sync::{Arc, Mutex};
@@ -300,8 +300,13 @@ fn remove_stale_temporaries(dir: &Path) {
 }
 
 /// Writes the header and `entries` to a temporary file, renames it to
-/// `path`, and opens `path` to append. The rename drops a cut last line, so
-/// each appended line starts on a new line.
+/// `path`, and returns the handle of that file to append. The rename drops a
+/// cut last line, so each appended line starts on a new line.
+///
+/// The handle stays on the file that holds the header of this run. A second
+/// run can rename its own file over `path` after this rename, and a new open
+/// of `path` then appends to the journal of that run. The std `File` on
+/// Windows opens with delete sharing, so the rename of an open file works.
 fn write_start(path: &Path, header: &JournalHeader, entries: &[Line]) -> Result<File, String> {
     let fail = |error: &dyn std::fmt::Display| format!("cannot write {}: {error}", path.display());
     if let Some(parent) = path.parent() {
@@ -315,20 +320,23 @@ fn write_start(path: &Path, header: &JournalHeader, entries: &[Line]) -> Result<
         text.push('\n');
     }
     let temporary = path.with_extension(format!("jsonl.{}.tmp", std::process::id()));
-    let written = File::create(&temporary)
-        .and_then(|mut file| {
-            file.write_all(text.as_bytes())?;
-            file.sync_data()
-        })
-        .and_then(|()| std::fs::rename(&temporary, path));
-    if let Err(error) = written {
-        let _ = std::fs::remove_file(&temporary);
-        return Err(fail(&error));
+    let written = File::create(&temporary).and_then(|mut file| {
+        file.write_all(text.as_bytes())?;
+        file.sync_data()?;
+        std::fs::rename(&temporary, path)?;
+        Ok(file)
+    });
+    match written {
+        Ok(file) => {
+            #[cfg(test)]
+            tests::after_rename(path);
+            Ok(file)
+        }
+        Err(error) => {
+            let _ = std::fs::remove_file(&temporary);
+            Err(fail(&error))
+        }
     }
-    OpenOptions::new()
-        .append(true)
-        .open(path)
-        .map_err(|error| fail(&error))
 }
 
 /// A new id for the journal header of a run: the process id, the time and a
```

**File**: `crates/api/src/mutation/journal/tests.rs` (modified, +34/-0)
```diff
@@ -1,5 +1,6 @@
 use super::*;
 use crate::mutation::result_cache::KeyFiles;
+use std::fs::OpenOptions;
 
 fn header() -> JournalHeader {
     JournalHeader {
@@ -422,3 +423,36 @@ fn a_resume_keeps_a_mutant_that_no_target_kills() {
         Some(not_killed)
     );
 }
+
+thread_local! {
+    static AFTER_RENAME: std::cell::Cell<Option<fn(&Path)>> = const { std::cell::Cell::new(None) };
+}
+
+/// Runs the hook that a test set, at the point where `write_start` has
+/// renamed its temporary file to the journal path.
+pub(super) fn after_rename(path: &Path) {
+    if let Some(hook) = AFTER_RENAME.with(std::cell::Cell::take) {
+        hook(path);
+    }
+}
+
+/// Renames the journal of another run over `path`, as a second run does.
+fn rename_other_run_over(path: &Path) {
+    let other = path.with_extension("other");
+    std::fs::write(&other, format!("{}\n", header_line("other-run"))).unwrap();
+    std::fs::rename(&other, path).unwrap();
+}
+
+#[test]
+fn a_run_appends_to_its_own_journal_when_another_run_replaces_the_path() {
+    let dir = tempfile::tempdir().unwrap();
+    AFTER_RENAME.with(|hook| hook.set(Some(rename_other_run_over)));
+    let opened = open(dir.path(), &header(), false).unwrap();
+    opened.journal.append("m1", "k1", &killed("t1"));
+    assert_eq!(
+        lines(dir.path()),
+        vec![header_line("other-run")],
+        "a run must not append to the journal of another run"
+    );
+    assert!(opened.journal.write_error().is_none());
+}
```

**File**: `crates/cli/src/telemetry.rs` (modified, +14/-14)
```diff
@@ -1932,36 +1932,36 @@ fn trim_spool_if_oversized(path: &Path) {
         return;
     }
     let keep_from = lines.len() - SPOOL_MAX_EVENTS;
-    rewrite_spool(path, &lines[keep_from..]);
+    let _ = rewrite_spool(path, &lines[keep_from..]);
 }
 
 /// Atomically replace the spool with `lines`, or remove it when `lines` is empty.
 ///
 /// The temp file is named per-process so a trim and a drain in different
 /// processes cannot clobber each other's staging file; the final `rename` is
 /// atomic, so a reader (or a process killed mid-write) sees either the old spool
-/// or the new one, never a torn file.
-fn rewrite_spool(path: &Path, lines: &[&str]) {
+/// or the new one, never a torn file. Returns the new content of the spool (an
+/// empty string when the spool is removed), or `None` when the spool did not
+/// change.
+fn rewrite_spool(path: &Path, lines: &[&str]) -> Option<String> {
     if lines.is_empty() {
-        let _ = std::fs::remove_file(path);
-        return;
+        let removed = std::fs::remove_file(path);
+        return removed
+            .map_or_else(|err| err.kind() == std::io::ErrorKind::NotFound, |()| true)
+            .then(String::new);
     }
-    let Some(parent) = path.parent() else {
-        return;
-    };
+    let parent = path.parent()?;
     let mut body = String::with_capacity(lines.iter().map(|line| line.len() + 1).sum());
     for line in lines {
         body.push_str(line);
         body.push('\n');
     }
     let tmp = parent.join(format!("telemetry-spool.{}.tmp", std::process::id()));
-    if std::fs::write(&tmp, body).is_ok() {
-        if std::fs::rename(&tmp, path).is_err() {
-            let _ = std::fs::remove_file(&tmp);
-        }
-    } else {
-        let _ = std::fs::remove_file(&tmp);
+    if std::fs::write(&tmp, &body).is_ok() && std::fs::rename(&tmp, path).is_ok() {
+        return Some(body);
     }
+    let _ = std::fs::remove_file(&tmp);
+    None
 }
 
 /// Drain any spooled telemetry events on a detached background thread.
```

**File**: `crates/cli/src/telemetry_prompt.rs` (modified, +21/-94)
```diff
@@ -7,7 +7,7 @@
 //! records the ask when it may. The count and the time stay on this
 //! machine and are never uploaded.
 
-use std::path::{Path, PathBuf};
+use std::path::Path;
 use std::process::ExitCode;
 use std::time::{Duration, SystemTime, UNIX_EPOCH};
 
@@ -24,10 +24,6 @@ const MAX_PROMPTS: u8 = 2;
 /// The least time between two forms.
 const MIN_PROMPT_GAP: Duration = Duration::from_hours(14 * 24);
 
-/// A lock file older than this belongs to a process that died, so a new
-/// claim may remove it.
-const STALE_LOCK: Duration = Duration::from_mins(1);
-
 const PROMPT_FILE_NAME: &str = "telemetry-prompt.json";
 const PROMPT_LOCK_NAME: &str = "telemetry-prompt.lock";
 
@@ -141,82 +137,26 @@ fn now_secs() -> u64 {
         .map_or(0, |elapsed| elapsed.as_secs())
 }
 
-/// A create-new lock file, so that two servers that claim at the same time
-/// cannot both ask. The file holds a token that is unique to this claim, so
-/// a claim removes only its own lock.
+/// An advisory OS lock on `telemetry-prompt.lock`, so that two servers that
+/// claim at the same time cannot both ask. The claim does not wait for the
+/// lock. The kernel releases the lock when the file handle closes, also when
+/// the process dies, so a lock file that a dead process left never blocks a
+/// claim. The lock file is never removed: a racer that opens the path after
+/// a removal would lock a different inode.
 struct PromptLock {
-    path: PathBuf,
-    token: String,
+    _file: std::fs::File,
 }
 
 impl PromptLock {
     fn acquire(path: &Path) -> Option<Self> {
-        let token = format!(
-            "{}-{}",
-            std::process::id(),
-            SystemTime::now()
-                .duration_since(UNIX_EPOCH)
-                .map_or(0, |elapsed| elapsed.as_nanos())
-        );
-        if Self::create(path, &token) {
-            return Some(Self {
-                path: path.to_path_buf(),
-                token,
-            });
-        }
-        if !Self::take_over_stale(path, &token) {
-            return None;
-        }
-        Self::create(path, &token).then(|| Self {
-            path: path.to_path_buf(),
-            token,
-        })
-    }
-
-    fn create(path: &Path, token: &str) -> bool {
-        let Ok(mut file) = std::fs::OpenOptions::new()
+        let file = std::fs::OpenOptions::new()
+            .create(true)
+            .truncate(false)
             .write(true)
-            .create_new(true)
             .open(path)
-        else {
-            return false;
-        };
-        std::io::Write::write_all(&mut file, token.as_bytes()).is_ok()
-    }
-
-    /// Remove a lock that a dead process left. The rename is atomic, so of
-    /// two claims that see the same stale lock, only one moves it. A claim
-    /// that moved a lock with other content (a fresh lock of another claim)
-    /// puts it back and gives up.
-    fn take_over_stale(path: &Path, token: &str) -> bool {
-        let Ok(seen) = std::fs::read_to_string(path) else {
-            return false;
-        };
-        // A modification time in the future (after a clock change) also
-        // counts as stale, so the lock cannot stop every later claim.
-        let stale = std::fs::metadata(path)
-            .and_then(|meta| meta.modified())
-            .is_ok_and(|modified| modified.elapsed().map_or(true, |age| age >= STALE_LOCK));
-        if !stale {
-            return false;
-        }
-        let moved = path.with_extension(format!("stale.{token}"));
-        if std::fs::rename(path, &moved).is_err() {
-            return false;
-        }
-        if std::fs::read_to_string(&moved).ok().as_deref() != Some(seen.as_str()) {
-            let _ = std::fs::rename(&moved, path);
-            return false;
-        }
-        std::fs::remove_file(&moved).is_ok()
-    }
-}
-
-impl Drop for PromptLock {
-    fn drop(&mut self) {
-        if std::fs::read_to_string(&self.path).ok().as_deref() == Some(self.token.as_str()) {
-            let _ = std::fs::remove_file(&self.path);
-        }
+            .ok()?;
+        file.try_lock().ok()?;
+        Some(Self { _file: file })
     }
 }
 
@@ -288,29 +228,16 @@ mod tests {
     }
 
     #[test]
-    fn a_stale_lock_is_taken_over_and_a_fresh_lock_is_kept() {
+    fn a_lock_file_of_a_dead_process_does_not_block_a_claim() {
         let dir = tempfile::tempdir().expect("temp dir");
         let lock = dir.path().join(PROMPT_LOCK_NAME);
         std::fs::write(&lock, "dead-claim").expect("write lock");
-        let old = SystemTime::now() - STALE_LOCK - Duration::from_secs(1);
-        std::fs::File::options()
-            .write(true)
-            .open(&lock)
-            .and_then(|file| file.set_modified(old))
-            .expect("age the lock");
-        let held = PromptLock::acquire(&lock).expect("a stale lock is taken over");
-        assert!(PromptLock::acquire(&lock).is_none(), "a fresh lock is kept");
-        drop(held);
-        assert!(!lock.exists(), "the claim 
```

**File**: `crates/cli/src/telemetry_spool_drain.rs` (modified, +72/-48)
```diff
@@ -5,19 +5,22 @@ use std::path::Path;
 
 use super::{SPOOL_LOCK_NAME, SPOOL_MAX_EVENTS, SpoolLock, parse_spool_line, rewrite_spool};
 
-/// POST spooled events oldest-first and drop the delivered ones in place.
+/// POST spooled events oldest-first and drop each delivered one in place.
 ///
 /// Generic over the uploader so tests can inject a fake without touching the
 /// network, and parameterized on the resolved install grouping token so tests
 /// never read the real env/config dir (the live resolution happens at the
-/// [`flush_spool_in_background`](super::flush_spool_in_background) spawn site). The flock is held for the whole drain so a concurrent drain or trim
-/// cannot rewrite the spool underneath it. Events are delivered oldest-first and
-/// the drain stops at the first POST failure (a likely-unreachable endpoint), so
-/// the removed set is always a prefix; the file is rewritten to the undelivered
-/// tail (capped, in case it grew while the endpoint was down). Crucially, if the
-/// thread is abandoned at process exit mid-upload, no rewrite runs and the spool
-/// is simply retried next run, bounded meanwhile by [`trim_spool_if_oversized`](super::trim_spool_if_oversized)
-/// rather than by this function completing.
+/// [`flush_spool_in_background`](super::flush_spool_in_background) spawn site).
+/// The flock is held for the whole drain so a concurrent drain or trim cannot
+/// rewrite the spool underneath it. The drain stops at the first POST failure
+/// (a likely-unreachable endpoint) and keeps the rest.
+///
+/// The spool is rewritten after each delivered event. Events carry no id, so
+/// the server cannot remove a copy: an event that stays in the spool after its
+/// upload is sent again by the next run. The thread is abandoned at process
+/// exit, so this rewrite cannot wait for the end of the drain. A drain that
+/// never completes is bounded by
+/// [`trim_spool_if_oversized`](super::trim_spool_if_oversized).
 pub(super) fn drain_spool_file<P>(spool: &Path, install_id: Option<&str>, mut post: P)
 where
     P: FnMut(&serde_json::Value, Option<&str>, Option<&str>) -> Result<(), String>,
@@ -26,54 +29,53 @@ where
     let Some(_lock) = SpoolLock::try_acquire(&lock_path) else {
         return;
     };
-    let Ok(contents) = std::fs::read_to_string(spool) else {
+    let Ok(mut known) = std::fs::read_to_string(spool) else {
         return;
     };
-    let lines: Vec<&str> = contents
-        .lines()
-        .map(str::trim)
-        .filter(|line| !line.is_empty())
-        .collect();
-    if lines.is_empty() {
+    let mut queue = spool_lines(&known);
+    if queue.is_empty() {
         let _ = std::fs::remove_file(spool);
         return;
     }
 
-    let mut removed = 0usize;
-    for line in &lines {
-        match parse_spool_line(line) {
-            // A corrupt (non-JSON) line cannot be delivered, so it is dropped.
-            Err(_) => removed += 1,
-            Ok((payload, parent_run)) => {
-                if post(&payload, parent_run.as_deref(), install_id).is_ok() {
-                    removed += 1;
-                } else {
-                    // The endpoint is likely unreachable; stop and keep the rest.
-                    break;
-                }
-            }
+    for _ in 0..queue.len() {
+        let Some(line) = queue.first() else {
+            return;
+        };
+        // A corrupt (non-JSON) line cannot be delivered, so it is dropped.
+        if let Ok((payload, parent_run)) = parse_spool_line(line)
+            && post(&payload, parent_run.as_deref(), install_id).is_err()
+        {
+            return;
         }
+        // Appends take no lock, so another process can add events during an
+        // upload. The file only grows while this lock is held, so every byte
+        // past the known content is a new event that the rewrite must keep.
+        let appended = std::fs::read_to_string(spool)
+            .ok()
+            .and_then(|now| now.get(known.len()..).map(spool_lines))
+            .unwrap_or_default();
+        queue.remove(0);
+        queue.extend(appended);
+        let keep_from = queue.len().saturating_sub(SPOOL_MAX_EVENTS);
+        queue.drain(..keep_from);
+        let lines: Vec<&str> = queue.iter().map(String::as_str).collect();
+        // A failed rewrite leaves the delivered event in the spool. More
+        // uploads would only add more events that the next run sends again.
+        let Some(written) = rewrite_spool(spool, &lines) else {
+            return;
+        };
+        known = written;
     }
+}
 
-    if removed == 0 {
-        return;
-    }
-    // Appends take no lock, so another process can add events during the
-    // uploads. The file only grows while this lock is held, so every byte
-    // past the first read is a new event that the rewrite must keep.
-    let appended = std::fs::read_to_string(spool)
-        .ok()
-        .and_then(|now| now.get(contents.len()..).map(str::to_owned))
-
```

**File**: `crates/lsp/src/document_state.rs` (modified, +18/-5)
```diff
@@ -8,6 +8,10 @@ use rustc_hash::FxHashMap;
 /// "diagnostic publish staleness" invariant.
 #[derive(Debug, Clone)]
 pub struct DocumentState {
+    /// The `did_open` that started this buffer. The server counts opens over
+    /// all documents, because a client starts the version of each open
+    /// again, so a reopened buffer can reach the version of an older one.
+    pub open_generation: u64,
     pub version: i32,
     pub text: String,
     /// The buffer is known to equal the file on disk: the client saved this
@@ -19,8 +23,9 @@ pub struct DocumentState {
 
 impl DocumentState {
     /// A buffer that is not known to equal the file on disk.
-    pub const fn new(version: i32, text: String) -> Self {
+    pub const fn new(open_generation: u64, version: i32, text: String) -> Self {
         Self {
+            open_generation,
             version,
             text,
             known_clean: false,
@@ -33,6 +38,7 @@ impl DocumentState {
 /// differs from what the disk-based analyzer saw.
 #[derive(Debug, Clone, Copy)]
 pub struct DocumentSnapshot {
+    pub open_generation: u64,
     pub version: i32,
     pub matches_disk: bool,
 }
@@ -52,6 +58,7 @@ pub fn document_matches_disk(uri: &Uri, text: &str) -> bool {
 /// An open document whose disk match a run must read the file to decide.
 pub struct PendingDiskCheck {
     uri: Uri,
+    open_generation: u64,
     version: i32,
     text: String,
 }
@@ -69,13 +76,15 @@ pub fn partition_document_snapshot(
             snapshot.insert(
                 uri.clone(),
                 DocumentSnapshot {
+                    open_generation: state.open_generation,
                     version: state.version,
                     matches_disk: true,
                 },
             );
         } else {
             checks.push(PendingDiskCheck {
                 uri: uri.clone(),
+                open_generation: state.open_generation,
                 version: state.version,
                 text: state.text.clone(),
             });
@@ -94,6 +103,7 @@ pub fn check_disk(checks: Vec<PendingDiskCheck>) -> Vec<(Uri, DocumentSnapshot)>
             (
                 check.uri,
                 DocumentSnapshot {
+                    open_generation: check.open_generation,
                     version: check.version,
                     matches_disk,
                 },
@@ -106,9 +116,10 @@ pub fn check_disk(checks: Vec<PendingDiskCheck>) -> Vec<(Uri, DocumentSnapshot)>
 ///
 /// A URI is stale when we cannot prove that the analysis ran against the same
 /// document state the LSP currently holds for that URI. Three conditions count:
-///   1. The URI was in the snapshot and the live version advanced past it
-///      (strict `>`; equal versions mean the same document state). The user
-///      edited the file during the analysis run.
+///   1. The URI was in the snapshot and the live buffer comes from a later
+///      `did_open`, or its version advanced past the snapshot (strict `>`;
+///      the same open and version mean the same document state). The user
+///      edited, or closed and reopened, the file during the analysis run.
 ///   2. The URI was in the snapshot and the live document is now absent
 ///      (closed via `did_close` between snapshot and publish; we cannot prove
 ///      the client still owns the document).
@@ -130,7 +141,9 @@ pub fn uri_is_stale(
 ) -> bool {
     match (snapshot.get(uri), live_documents.get(uri)) {
         (Some(snapshot_state), Some(live_state)) => {
-            !snapshot_state.matches_disk || live_state.version > snapshot_state.version
+            !snapshot_state.matches_disk
+                || live_state.open_generation != snapshot_state.open_generation
+                || live_state.version > snapshot_state.version
         }
         (Some(_), None) => true,
         (None, Some(live_state)) => {
```

**File**: `crates/lsp/src/lib.rs` (modified, +81/-14)
```diff
@@ -418,6 +418,11 @@ struct FallowLspServer {
     scheduler: Arc<StdMutex<RunScheduler>>,
     /// A debounce task waits for the scheduler deadline. One at a time.
     debounce_armed: Arc<AtomicBool>,
+    /// The number of `did_open` notifications so far. See
+    /// `DocumentState::open_generation`.
+    open_generation: Arc<AtomicU64>,
+    #[cfg(test)]
+    debounce_tasks: Arc<DebounceTaskCount>,
     /// The log lines of the last run for config patterns without a location
     /// in a config file. A run logs them only when they changed, so an
     /// unchanged config does not repeat them on every analysis.
@@ -670,10 +675,12 @@ impl LanguageServer for FallowLspServer {
         let TextDocumentItem {
             uri, version, text, ..
         } = params.text_document;
-        self.documents
-            .write()
-            .await
-            .insert(uri.clone(), DocumentState::new(version, text));
+        // Take the generation under the write lock, so two opens of one URI
+        // insert in the order of their generations.
+        let mut documents = self.documents.write().await;
+        let generation = self.next_open_generation();
+        documents.insert(uri.clone(), DocumentState::new(generation, version, text));
+        drop(documents);
 
         if self.client_pulls.load(Ordering::SeqCst) {
             self.client
@@ -689,10 +696,17 @@ impl LanguageServer for FallowLspServer {
 
     async fn did_change(&self, params: DidChangeTextDocumentParams) {
         if let Some(change) = params.content_changes.into_iter().last() {
-            self.documents.write().await.insert(
-                params.text_document.uri,
-                DocumentState::new(params.text_document.version, change.text),
+            let uri = params.text_document.uri;
+            let mut documents = self.documents.write().await;
+            let generation = documents.get(&uri).map_or_else(
+                || self.next_open_generation(),
+                |state| state.open_generation,
             );
+            documents.insert(
+                uri,
+                DocumentState::new(generation, params.text_document.version, change.text),
+            );
+            drop(documents);
         }
     }
 
@@ -737,10 +751,10 @@ impl LanguageServer for FallowLspServer {
             .get(uri)
             .is_some_and(|snapshot| snapshot.matches_disk)
             && self.documents.read().await.get(uri).is_some_and(|live| {
-                analysis
-                    .document_versions
-                    .get(uri)
-                    .is_some_and(|snapshot| snapshot.version == live.version)
+                analysis.document_versions.get(uri).is_some_and(|snapshot| {
+                    snapshot.open_generation == live.open_generation
+                        && snapshot.version == live.version
+                })
             })
         {
             input = input.with_current_absent_prop_source(&file_content);
@@ -838,6 +852,9 @@ impl FallowLspServer {
             cancellation: Arc::new(AtomicBool::new(false)),
             scheduler: Arc::new(StdMutex::new(RunScheduler::default())),
             debounce_armed: Arc::new(AtomicBool::new(false)),
+            open_generation: Arc::new(AtomicU64::new(0)),
+            #[cfg(test)]
+            debounce_tasks: Arc::default(),
             logged_config_patterns: Arc::default(),
             analysis_runner: Arc::new(run_blocking_analysis),
         }
@@ -942,6 +959,10 @@ impl FallowLspServer {
         });
     }
 
+    fn next_open_generation(&self) -> u64 {
+        self.open_generation.fetch_add(1, Ordering::SeqCst)
+    }
+
     fn lock_sessions(&self) -> std::sync::MutexGuard<'_, session_store::EditorSessionStore> {
         self.editor_sessions
             .lock()
@@ -974,12 +995,20 @@ impl FallowLspServer {
         if self.debounce_armed.swap(true, Ordering::SeqCst) {
             return;
         }
+        #[cfg(test)]
+        self.debounce_tasks.enter();
         let server = self.clone();
         tokio::spawn(async move {
             server.debounce_then_run().await;
+            #[cfg(test)]
+            server.debounce_tasks.leave();
         });
     }
 
+    #[expect(
+        clippy::significant_drop_tightening,
+        reason = "the guard moves into the run, which holds it until the run ends"
+    )]
     async fn debounce_then_run(&self) {
         loop {
             let deadline = self.lock_scheduler().run_deadline();
@@ -988,9 +1017,22 @@ impl FallowLspServer {
                     tokio::time::sleep_until(deadline).await;
                 }
                 Some(_) => {
-                    // Disarm first: an event during the run arms the next task.
+                    let guard = self.analysis_guard.lock().await;
+                    // An event while this task waited for the guard moved the
+                    // deadline, so the debounce applies again.
+                    if self
+                        .loc
```

---

### Incident Patch 3: `a2bc4534` (2026-11-28)
**Commit Message**: fix(audit): private snapshot directory and no ignore files from above the top level (#5495)

* fix(audit): read audit cache sidecars only when this user owns them

The .sha and .last-used sidecars of a reusable audit snapshot sit in the
temp dir. Their readers checked the file type and size, but not the owner.
Both readers now use the owner check that the sidecar writers already use,
so a sidecar of another user reads as absent.

The unit tests of base_worktree.rs move to base_worktree_tests.rs, so the
file stays below the size limit.

Signed-off-by: Bart Waardenburg <[REDACTED_EMAIL]>

* fix(discover): apply no .ignore rules from above a repository top level

A walk applied the .ignore file of each directory above its root, also
above the top level of a Git repository. Git applies no ignore file from
above a repository. An audit walks its base snapshot from a top level in
the temp dir, so a .ignore file in the temp dir changed which base files
the analysis saw.

A walk from a repository top level now sets parents(false). The walk
still checks the parent files, because the ignore crate opens them. A
root below the top level keeps the rules of the repository.

Signed-off-by: Bart Wa

**File**: `.github/workflows/ci.yml` (modified, +1/-0)
```diff
@@ -195,6 +195,7 @@ jobs:
               - 'crates/engine/src/repo_refs.rs'
               - 'crates/engine/src/repo_refs_linked_worktree.rs'
               - 'crates/engine/src/base_worktree_orphans.rs'
+              - 'crates/engine/src/audit_snapshot_dir.rs'
               - 'crates/engine/src/shell_quote.rs'
               - 'crates/engine/src/validate.rs'
               - 'crates/engine/src/write_guard.rs'
```

**File**: `Cargo.lock` (modified, +1/-0)
```diff
@@ -1313,6 +1313,7 @@ dependencies = [
  "proptest",
  "rayon",
  "rustc-hash",
+ "rustix",
  "serde",
  "serde_json",
  "sha2",
```

**File**: `changelog.d/fix-private-audit-snapshot-dir.md` (added, +9/-0)
```diff
@@ -0,0 +1,9 @@
+### Changed
+
+- **`fallow audit` keeps its base snapshots in a directory of the user on Unix.** The base snapshot of `--base` and the staged tree of `--staged` were directories directly in the temp dir. They are now in `fallow-audit-snapshots-<uid>` inside the temp dir, with mode 0700. Fallow does not use that path when it is a link, is not a directory, belongs to another user, or gives access to other users: the audit then prints a warning and stops with exit code 2. The cache sweep and `fallow audit-cache prune` and `remove` also visit the snapshots that earlier versions left in the temp dir. Windows keeps the snapshots in the temp dir, which is already private to the user.
+- **A walk inside a repository applies no `.ignore` file from a directory above the repository top level.** Git already applies no `.gitignore` from above a repository. Before, a `.ignore` file above the top level, for example in the temp dir above an audit base snapshot, could hide files from the analysis. The ignore files between the root and the top level, the global excludes file of Git and their order of precedence do not change. A root inside a nested repository no longer gets the `.ignore` files of the outer repository, because they are above its top level. A walk outside a repository is unchanged.
+- **Module resolution and project discovery in an audit base snapshot stop at the snapshot root.** The lookups of `node_modules`, `package.json`, `tsconfig.json`, Yarn PnP files, lockfiles and workspace roots no longer read the directories above the snapshot, so files there cannot change the base result of `fallow audit`.
+
+### Fixed
+
+- **The audit cache reads its `.sha` and `.last-used` files only when the user owns them.** A file of another user at one of these paths now reads as absent, so the audit rebuilds the snapshot.
```

**File**: `crates/cli/src/audit_cache_prune.rs` (modified, +17/-9)
```diff
@@ -10,7 +10,7 @@ use std::process::ExitCode;
 
 use crate::base_worktree::{
     CacheMaxAgeSource, ResolvedCacheMaxAge, SweepDecision, SweepEntry, SweepMode, SweepPass,
-    SweepScope, SweepSizes, log_sweep_entries, resolve_cache_max_age_with_source,
+    SweepReport, SweepScope, SweepSizes, log_sweep_entries, resolve_cache_max_age_with_source,
     sweep_reusable_caches_with_report,
 };
 use crate::report::{format_bytes, plural};
@@ -50,14 +50,18 @@ pub fn run_audit_cache_prune(opts: &AuditCachePruneOptions<'_>) -> ExitCode {
         SweepMode::Apply
     };
     let cache_dir = project_cache_dir(opts);
-    let mut report = sweep_reusable_caches_with_report(
-        opts.root,
-        resolved.max_age,
-        &scan_root,
-        mode,
-        SweepSizes::Measure,
-        SweepScope::All,
-    );
+    let mut report = SweepReport::default();
+    for dir in fallow_engine::audit_snapshot_dir::audit_snapshot_scan_dirs() {
+        let part = sweep_reusable_caches_with_report(
+            opts.root,
+            resolved.max_age,
+            &dir,
+            mode,
+            SweepSizes::Measure,
+            SweepScope::All,
+        );
+        report.entries.extend(part.entries);
+    }
     report
         .entries
         .extend(crate::audit::sweep_base_snapshot_cache(
@@ -69,6 +73,10 @@ pub fn run_audit_cache_prune(opts: &AuditCachePruneOptions<'_>) -> ExitCode {
     report
         .entries
         .sort_by(|left, right| left.path.cmp(&right.path));
+    // Each scan also visits the Git-registered entries of the repository.
+    report
+        .entries
+        .dedup_by(|left, right| left.path == right.path);
     log_sweep_entries(&report, mode, resolved.max_age);
 
     let counts = PruneCounts::tally(&report.entries);
```

**File**: `crates/cli/src/audit_staged.rs` (modified, +1/-1)
```diff
@@ -154,7 +154,7 @@ fn staged_worktree_path() -> Option<PathBuf> {
         .duration_since(SystemTime::UNIX_EPOCH)
         .ok()?
         .as_nanos();
-    Some(std::env::temp_dir().join(format!(
+    Some(crate::base_worktree::ensure_snapshot_dir()?.join(format!(
         "fallow-audit-base-{}-staged-{nanos}-{seq}",
         std::process::id()
     )))
```

**File**: `crates/cli/src/base_worktree.rs` (modified, +93/-166)
```diff
@@ -108,6 +108,7 @@ impl BaseWorktree {
         base_sha: &str,
         workspace_patterns: &[String],
     ) -> Option<Self> {
+        ensure_snapshot_dir()?;
         let path = reusable_audit_worktree_path(repo_root);
         let reusable_lock =
             ReusableWorktreeLock::try_acquire(&path, "falling back to non-reusable worktree")?;
@@ -204,12 +205,21 @@ fn non_reusable_worktree_path() -> Option<PathBuf> {
         .duration_since(SystemTime::UNIX_EPOCH)
         .ok()?
         .as_nanos();
-    Some(std::env::temp_dir().join(format!(
+    Some(ensure_snapshot_dir()?.join(format!(
         "fallow-audit-base-{}-{nanos}-{seq}",
         std::process::id()
     )))
 }
 
+/// Create and check the snapshot directory of this user. A refusal gets a
+/// warning that names the directory, because the audit then cannot build its
+/// base snapshot.
+pub fn ensure_snapshot_dir() -> Option<PathBuf> {
+    fallow_engine::audit_snapshot_dir::ensure_audit_snapshot_dir()
+        .map_err(|error| tracing::warn!("{error}"))
+        .ok()
+}
+
 /// RAII cleanup guard for a freshly-created git worktree directory.
 ///
 /// Armed before the `git worktree add` subprocess runs. If the holder returns
@@ -345,22 +355,32 @@ fn stamp_last_used(reusable_path: &Path, owner_root: Option<&Path>) {
 fn read_last_used_owner(reusable_path: &Path) -> Option<PathBuf> {
     const MAX_OWNER_SIDECAR_BYTES: u64 = 4096;
 
-    let sidecar = reusable_worktree_last_used_path(reusable_path);
-    let metadata = std::fs::symlink_metadata(&sidecar).ok()?;
-    if !metadata_is_regular_file(&metadata) || metadata.len() > MAX_OWNER_SIDECAR_BYTES {
+    let contents = read_trusted_sidecar(
+        &reusable_worktree_last_used_path(reusable_path),
+        MAX_OWNER_SIDECAR_BYTES,
+    )?;
+    let owner = contents.trim();
+    if owner.is_empty() {
+        return None;
+    }
+    Some(PathBuf::from(owner))
+}
+
+/// Read a sidecar of at most `max_bytes`. A sidecar that is not a regular
+/// file of this user (see [`sidecar_metadata_is_trusted`]) reads as absent:
+/// in a shared temp dir another user can create a file at a sidecar path.
+fn read_trusted_sidecar(sidecar: &Path, max_bytes: u64) -> Option<String> {
+    let metadata = std::fs::symlink_metadata(sidecar).ok()?;
+    if !sidecar_metadata_is_trusted(&metadata) || metadata.len() > max_bytes {
         return None;
     }
     let mut contents = String::new();
     std::fs::File::open(sidecar)
         .ok()?
-        .take(MAX_OWNER_SIDECAR_BYTES)
+        .take(max_bytes)
         .read_to_string(&mut contents)
         .ok()?;
-    let owner = contents.trim();
-    if owner.is_empty() {
-        return None;
-    }
-    Some(PathBuf::from(owner))
+    Some(contents)
 }
 
 fn open_or_create_owned_sidecar(path: &Path) -> std::io::Result<std::fs::File> {
@@ -390,7 +410,24 @@ fn open_or_create_owned_sidecar(path: &Path) -> std::io::Result<std::fs::File> {
 fn sidecar_metadata_is_trusted(metadata: &std::fs::Metadata) -> bool {
     use std::os::unix::fs::MetadataExt as _;
 
-    metadata_is_regular_file(metadata) && metadata.uid() == rustix::process::geteuid().as_raw()
+    metadata_is_regular_file(metadata) && metadata.uid() == sidecar_owner_uid()
+}
+
+/// The user that must own a sidecar before fallow trusts it: the effective
+/// user. A test can name another user, because a test cannot create a file
+/// that another user owns.
+#[cfg(unix)]
+fn sidecar_owner_uid() -> u32 {
+    #[cfg(test)]
+    if let Some(uid) = SIDECAR_OWNER_OVERRIDE.with(std::cell::Cell::get) {
+        return uid;
+    }
+    rustix::process::geteuid().as_raw()
+}
+
+#[cfg(all(test, unix))]
+thread_local! {
+    static SIDECAR_OWNER_OVERRIDE: std::cell::Cell<Option<u32>> = const { std::cell::Cell::new(None) };
 }
 
 #[cfg(not(unix))]
@@ -550,20 +587,29 @@ fn load_audit_config(
 /// On Unix the `.lock` sidecar goes with the entry, unlinked under the lock;
 /// see [`ReusableWorktreeLock`] for why that is race-safe. Windows keeps it.
 pub fn sweep_old_reusable_caches(repo_root: &Path, max_age: Option<Duration>, quiet: bool) {
-    sweep_old_reusable_caches_in(repo_root, max_age, quiet, &std::env::temp_dir());
+    let removed = fallow_engine::audit_snapshot_dir::audit_snapshot_scan_dirs()
+        .iter()
+        .map(|scan_root| sweep_scan_root(repo_root, max_age, scan_root))
+        .sum();
+    report_reclaimed_caches(removed, quiet);
 }
 
 /// Scan-root-injectable body of [`sweep_old_reusable_caches`]. Production
-/// always passes `std::env::temp_dir()`; tests pass a private per-test
-/// directory so one test's cross-repo pass never scans (and reclaims)
-/// another test's fixtures or a developer's real ownerless caches in the
-/// shared temp dir.
+/// passes each directory of `audit_snapshot_scan_dirs`; tests pass a private
+/// per-test directory so one test's cross-repo pass never scans (and
+/// reclaims) another test's fixtures or a developer's real ownerless caches
+/// in the shared tem
```

**File**: `crates/cli/src/base_worktree_sha_sidecar.rs` (modified, +4/-14)
```diff
@@ -1,11 +1,11 @@
 //! The `.sha` sidecar of a reusable audit snapshot: the identity of the
 //! snapshot that readiness compares before a reuse.
 
-use std::io::{Read, Write};
+use std::io::Write;
 use std::path::{Path, PathBuf};
 use std::sync::atomic::{AtomicU64, Ordering};
 
-use super::{REUSABLE_SHA_SUFFIX, metadata_is_regular_file, sidecar_path};
+use super::{REUSABLE_SHA_SUFFIX, read_trusted_sidecar, sidecar_path};
 
 /// Sidecar path recording the base SHA a reusable cache entry was
 /// materialized at. Lives next to the cache directory like the `.last-used` /
@@ -76,16 +76,6 @@ pub(super) fn read_reusable_sha(path: &Path) -> Option<String> {
     // newlines take 88 bytes.
     const MAX_SHA_SIDECAR_BYTES: u64 = 129;
 
-    let sidecar = reusable_worktree_sha_path(path);
-    let metadata = std::fs::symlink_metadata(&sidecar).ok()?;
-    if !metadata_is_regular_file(&metadata) || metadata.len() > MAX_SHA_SIDECAR_BYTES {
-        return None;
-    }
-    let mut contents = String::new();
-    std::fs::File::open(sidecar)
-        .ok()?
-        .take(MAX_SHA_SIDECAR_BYTES)
-        .read_to_string(&mut contents)
-        .ok()?;
-    Some(contents.trim().to_owned())
+    read_trusted_sidecar(&reusable_worktree_sha_path(path), MAX_SHA_SIDECAR_BYTES)
+        .map(|contents| contents.trim().to_owned())
 }
```

**File**: `crates/cli/src/base_worktree_tests.rs` (added, +177/-0)
```diff
@@ -0,0 +1,177 @@
+use super::*;
+
+/// A sidecar that another user owns says nothing about this user's
+/// snapshot, so neither reader returns its text.
+#[cfg(unix)]
+#[test]
+fn sidecar_readers_ignore_a_sidecar_of_another_user() {
+    let tmp = tempfile::tempdir().unwrap();
+    let cache = tmp
+        .path()
+        .join("fallow-audit-base-cache-0000000000000000-root-0000000000000000");
+    std::fs::write(reusable_worktree_sha_path(&cache), "abc\n").unwrap();
+    std::fs::write(reusable_worktree_last_used_path(&cache), "/owner/root\n").unwrap();
+    assert_eq!(read_reusable_sha(&cache).as_deref(), Some("abc"));
+    assert_eq!(
+        read_last_used_owner(&cache),
+        Some(PathBuf::from("/owner/root"))
+    );
+
+    let other_user = rustix::process::geteuid().as_raw().wrapping_add(1);
+    SIDECAR_OWNER_OVERRIDE.with(|owner| owner.set(Some(other_user)));
+    let sha = read_reusable_sha(&cache);
+    let owner = read_last_used_owner(&cache);
+    SIDECAR_OWNER_OVERRIDE.with(|owner| owner.set(None));
+
+    assert_eq!(sha, None);
+    assert_eq!(owner, None);
+}
+
+/// Git prints a top level that ends in a space as it is. Trimming the
+/// space would name the sibling `web`, here a link to another project,
+/// and canonicalizing would follow that link.
+#[cfg(unix)]
+#[test]
+fn git_toplevel_keeps_trailing_blanks_of_the_path() {
+    let tmp = tempfile::tempdir().unwrap();
+    let base = dunce::canonicalize(tmp.path()).unwrap();
+    let repo = base.join("web ");
+    let other = base.join("other-project");
+    std::fs::create_dir_all(&repo).unwrap();
+    std::fs::create_dir_all(&other).unwrap();
+    std::os::unix::fs::symlink("other-project", base.join("web")).unwrap();
+    let init = std::process::Command::new("git")
+        .args(["init", "-q"])
+        .current_dir(&repo)
+        .env("GIT_CONFIG_NOSYSTEM", "1")
+        .env("GIT_CONFIG_GLOBAL", "/dev/null")
+        .env_remove("GIT_DIR")
+        .env_remove("GIT_WORK_TREE")
+        .status()
+        .unwrap();
+    assert!(init.success());
+
+    assert_eq!(git_toplevel(&repo), Some(repo.clone()));
+    assert_eq!(
+        crate::agent_install::resolve_root(&repo.join("."), false),
+        repo
+    );
+}
+
+/// Many threads minting a non-reusable worktree path at the same instant
+/// must each get a distinct path. Before the monotonic counter, concurrent
+/// callers read the same non-monotonic `nanos` and collided, so two parallel
+/// `audit` runs in one process raced on `git worktree add` and one aborted
+/// with a generic error (a flaky exit 2 under parallel unit tests).
+#[test]
+fn non_reusable_worktree_paths_are_unique_under_concurrency() {
+    const N: usize = 64;
+    let barrier = std::sync::Barrier::new(N);
+    let paths = std::sync::Mutex::new(Vec::with_capacity(N));
+    std::thread::scope(|s| {
+        for _ in 0..N {
+            let barrier = &barrier;
+            let paths = &paths;
+            s.spawn(move || {
+                barrier.wait();
+                let path = non_reusable_worktree_path().expect("path should build");
+                paths.lock().unwrap().push(path);
+            });
+        }
+    });
+    let mut paths = paths.into_inner().unwrap();
+    assert_eq!(paths.len(), N);
+    paths.sort();
+    paths.dedup();
+    assert_eq!(paths.len(), N, "non-reusable worktree paths collided");
+}
+
+/// The pid stays the first segment so orphan-sweep parsing keeps working.
+#[test]
+fn non_reusable_worktree_path_pid_is_parseable() {
+    let path = non_reusable_worktree_path().expect("path should build");
+    let name = path.file_name().unwrap().to_str().unwrap();
+    assert!(is_fallow_audit_worktree_path(&path));
+    assert!(!is_reusable_audit_worktree_path(&path));
+    assert_eq!(audit_worktree_pid(name), Some(std::process::id()));
+}
+
+#[test]
+fn directory_size_bytes_sums_regular_files_recursively() {
+    let temp = tempfile::TempDir::new().expect("temp dir should be created");
+    let root = temp.path().join("cache");
+    std::fs::create_dir_all(root.join("node_modules/dep")).expect("tree should be created");
+    std::fs::write(root.join("a.txt"), vec![0u8; 10]).expect("file should be written");
+    std::fs::write(root.join("node_modules/dep/b.js"), vec![0u8; 32])
+        .expect("nested file should be written");
+    // A gitignore inside the snapshot must NOT hide the mass being
+    // measured (the walk is deliberately ignore-crate-free).
+    std::fs::write(root.join(".gitignore"), "node_modules\n").expect("gitignore should be written");
+
+    let size = directory_size_bytes(&root).expect("size walk should succeed");
+    assert_eq!(size, 10 + 32 + "node_modules\n".len() as u64);
+    assert_eq!(
+        directory_size_bytes(&temp.path().join("missing")),
+        None,
+        "an absent directory reports no size",
+    );
+}
+
+#[cfg(unix)]
+#[test]
+fn directory_size_bytes_never_follows_symlinks() {
+    let temp = tempfile::TempDir::new().expect("temp 
```

#### Recent Merged Pull Requests:
- **PR #5539** (2026-11-29): perf(mutation): use each core of a small machine by default (@BartWaardenburg)
- **PR #5536** (2026-11-29): fix(mutation): keep a test file that reads a changed export through this (@BartWaardenburg)
- **PR #5531** (2026-11-29): perf(mutation): settle a timeout with a fast control run and no retry (@BartWaardenburg)
- **PR #5525** (2026-11-29): chore(deps): update curve25519-dalek to 5.1.0 (@BartWaardenburg)
- **PR #5523** (2026-11-29): perf(core): classify the arguments of a script command once (@BartWaardenburg)
- **PR #5521** (2026-11-29): fix: close LSP, telemetry and mutation journal races (@BartWaardenburg)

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

## X. close crash, signal and race gaps in caches, watch, MCP and fix

**RULE**:
When implementing operations in `changelog.d/fix-model-checked-state-machines.md`, engineers MUST enforce rigorous boundary validation, safe state transitions, and memory/concurrency invariants as established by production defect remediation in fallow-rs/fallow. All inputs crossing module boundaries must be explicitly verified before state persistence.

**WHY**:
Prevents defects observed in production commit `ffdec188`: close crash, signal and race gaps in caches, watch, MCP and fix. Unvalidated execution paths cause runtime exceptions, race conditions, and silent state corruption under concurrent workloads.

**WHEN TO APPLY**:
Subsystems managing Rust data structures, boundary deserialization, API parsing, or resource lifecycles matching `changelog.d/fix-model-checked-state-machines.md`.

**VERIFIED IMPLEMENTATION PATTERN**:
```rust
// Verified production-grade fix pattern:
### Fixed

- **`fallow audit` no longer compares against a wrong base commit when another audit holds the base snapshot.** The one-time snapshot of that case checked out the base ref again, not the SHA of the cache key. A fetch between the two steps gave a snapshot of another commit, and the cache then kept that result under the old SHA. The snapshot now checks out the SHA.
- **`fallow audit` no longer reuses a base snapshot that a cache removal left half deleted.** The removal now deletes the readiness mark of the snapshot first, so a removal that stops part way leaves an entry that the next audit builds again.
- **`fallow watch` runs again after the kernel drops file events.** An event queue overflow, for example during a large `git checkout` or `npm install`, gave one rescan event without paths, and the watch kept the old results. A rescan event now starts an analysis.
- **`fallow watch` runs again when a nested `.gitignore` or `.git/info/exclude` changes.** Discovery reads these files, but the watch reacted only to the root `.gitignore`.
- **The MCP server no longer leaves a CLI process running after the client disconnects.** The server now ends the process tree of each call th
```

**NEGATIVE CONSTRAINT**:
```rust
// Induced defect failure mode:
// Defect-prone omission of boundary validation
```

**VERIFICATION METHOD**:
Automated regression test asserting that input states reproducing defect `ffdec188` are properly handled with clean fallback behavior.


## 3. Application to AI-Builder-Brain Project Construction
- **Applied Blueprints**: `astro-tailwind-v4`, `fullstack-ai-saas`, `universal-native-factory`
- **Regression Shield**: Prevents architectural drift across construction cycles.
