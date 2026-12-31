# Domain H — Technical Construction Intelligence: Technical Construction Intelligence: erkamyaman-sleepytoken-learnings Core Invariants

<!-- PROVENANCE_START
{
  "source_repository": "erkamyaman-sleepytoken-learnings",
  "source_url": "unknown",
  "source_version": "HEAD",
  "license": "Open-Source",
  "timestamp": "2026-12-31T08:51:49.568Z",
  "ai_provider": "universal-multi-artifact-distributor",
  "generator_version": "2.0.0-universal",
  "learning_id": "LEARN-EVO-erkamyaman-sleepytoken-learnings",
  "canonical_classification": "domain_intelligence"
}
PROVENANCE_END -->
> **Provenance**: Harvested from [erkamyaman-sleepytoken-learnings](unknown) (Revision: `HEAD`).  
> **License**: Open-Source | **Timestamp**: `2026-12-31T08:51:49.568Z`  
> **Learning ID**: `LEARN-EVO-erkamyaman-sleepytoken-learnings`


## 1. Domain Taxonomy & Context
- **Canonical Domain**: Domain H (Technical Construction Intelligence)
- **Secondary Corroborating Domains**: M (Feedback & Evolution Intelligence), K (Quality & Verification Intelligence), I (Content & Information Intelligence), D (Research & Knowledge Intelligence), A (Human & Need Intelligence), G (Architecture Intelligence), J (Search & Distribution Intelligence)
- **Confidence Rating**: 68%

## 2. Core Domain Invariants & Discovered Laws
The following architectural invariants have been empirically discovered and recorded from erkamyaman-sleepytoken-learnings:

> **Canonical Learning Artifact**: `07_PROJECT_LEARNING/erkamyaman-sleepytoken-learnings.md`  
> **Source**: github ([https://github.com/erkamyaman/sleepytoken](https://github.com/erkamyaman/sleepytoken))  
> **Source Version**: `ede4a956`  
> **License**: MIT  
> **Synthesized By**: google-gemini-cloud-agent  
> **Timestamp**: 2026-12-31T08:51:01.817Z  
> **Learning ID**: `learn-github-erkamyaman-sleepytoken`  
> **Pipeline Version**: `2.0.0`  
> **Status**: VERIFIED_EMPIRICAL_INTELLIGENCE  
> **Data Governance**: CLASSIFICATION: PUBLIC. Sanitized against PII/secrets.  
> **Policy Invariant**: Strictly for engineering retrieval and architecture documentation. Distillation prohibited.  

---

# Project Learning Record (Full-Spectrum Forensic Harvest): erkamyaman/sleepytoken

---

## 1. Executive Forensic Architecture & System Mechanics

### Exact Technical Problem Solved
Commercial AI coding assistants (Claude Code, OpenAI Codex, Google Gemini CLI, Antigravity/Agy, xAI Grok Build, Cursor Agent, GitHub Copilot CLI, Aider, Goose, Qwen Code, Factory Droid, Amp, OpenCode) operate under quota windows (e.g., 5-hour rolling limits, daily budgets, weekly caps). Unused allocations expire upon window reset. 

`sleepytoken` executes an unattended overnight batch-processing loop:
1. **Mines** human thought artifacts across local development environments (Obsidian/Logseq Markdown notes, Org-mode buffers, source code `TODO`/`FIXME` comments, git repositories, and prior interactive LLM chat session history files).
2. **Synthesizes & De-duplicates** unstructured candidate ideas via heuristics and token-weight scoring.
3. **Selects** scoped tasks and iteratively "grills" them into deterministic specifications (`SPEC.md`).
4. **Dispatches** coding agents concurrently in isolated sandboxes while intercepting transient vs. hard quota limits.
5. **Rotates** tasks across alternative agents when rate limits hit, sleeps until exact reset timestamps extracted from unstructured agent CLI text outputs, and hands off context via `NOTES.md`.
6. **Maintains Host Liveness** via OS-native kernel power assertion interfaces (`caffeinate`, `systemd-inhibit`, `SetThreadExecutionState`).

### Architectural Boundaries & Subsystem Map

```
┌─────────────────────────────────────────────────────────────────────────────────────────────┐
│                                       CLI / RUNTIME INIT                                    │
│  src/main.rs ──► src/init.rs (Atomic Config Sync, Symlink Traversal Guard <= 40)            │
│  src/config.rs (TOML Invariants, BOM Stripping, Overflow-Checked Durations)                 │
└────────────────────────────────────────────────┬────────────────────────────────────────────┘
                                                 │
                                                 ▼
┌─────────────────────────────────────────────────────────────────────────────────────────────┐
│                                     IDEA MINING ENGINE                                      │
│  src/sources/ (notes.rs, sessions.rs, repos.rs, trackers.rs, opencode.rs, org.rs)           │
│  ├─ Decompress: ruzstd (.zst Codex sessions)                                                │
│  ├─ Database Query: rusqlite (Goose sessions.db, OpenCode opencode.db)                       │
│  ├─ Content Scrubbing: src/ideas.rs (Label Un-nesting, Regex Redactor: AWS/GitHub/Stripe/URL)│
│  └─ Pre-filtering: Zero-allocation JSON token screening (e.g., "\"is_bash\"")               │
└────────────────────────────────────────────────┬────────────────────────────────────────────┘
                                                 │
                                                 ▼
┌─────────────────────────────────────────────────────────────────────────────────────────────┐
│                                    COORDINATION RUNNER                                      │
│  src/night.rs & src/runner.rs                                                               │
│  ├─ Host Sleep Prevention: src/awake.rs (macOS caffeinate, Linux systemd, Win32 Power API)  │
│  ├─ Process Supervision & Group Termination (Unix PGID kills, Win32 Job Objects)            │
│  ├─ Broken-Pipe Shielded Event Log: src/events.rs (safe_println!, ANSI split storage)       │
│  ├─ Limit Extraction & Dynamic Rescheduling: src/limits.rs (Wall-clock reset parser)        │
│  └─ Task Transition State Machine: SPEC.md -> NOTES.md -> ISSUE_COMMENT.md / QUESTIONS.md    │
└─────────────────────────────────────────────────────────────────────────────────────────────┘
```

---

## 2. Net-New Universal Engineering Rules (Candidates for Master Brain)

### 1. Atomic Symlink-Preserving Configuration Mutation Rule
**RULE**:
When persisting configuration or state files over existing paths, software MUST detect symbolic links before executing atomic file replacements (write-to-temp-then-rename). If the target path is a symlink, the process MUST resolve the final canonical physical file target via bounded iteration (maximum 40 traversals to prevent infinite link loops) and execute the atomic replacement on the resolved physical path directly. Software MUST NOT execute `rename(tmp, symlink_path)`, as POSIX and Windows filesystem semantics will destroy the symlink pointer and replace it with a regular file, breaking external dotfile/vault managers.

**WHY**:
Developer dotfiles and agent configurations are frequently symlinked across partitions or into synchronization vaults (e.g., Chezmoi, Nix, Git submodules, Obsidian vaults). Standard atomic writes create a temporary file and issue a rename syscall over the target. On POSIX filesystems (`rename(2)`) and Windows (`SetFileInformationByHandle`), overwriting a symlink severs the link and turns it into a standalone file. Unresolved recursive links trigger stack overflows or denial-of-service hangs unless explicitly bounded.

**WHEN TO APPLY**:
Any configuration manager, CLI tool, or state store that writes to user configuration paths (e.g., `~/.config/...`, `~/.sleepytoken/config.toml`, dotfile targets) in Rust, C++, Go, or Python.

**VERIFIED IMPLEMENTATION PATTERN**:
```rust
use std::fs::{self, OpenOptions};
use std::io::{ErrorKind, Write};
use std::path::{Path, PathBuf};
use std::sync::atomic::{AtomicU64, Ordering};
use anyhow::{bail, Context, Result};

static TEMP_SEQUENCE: AtomicU64 = AtomicU64::new(0);

pub fn resolve_symlink_bounded(path: &Path, max_depth: usize) -> Result<PathBuf> {
    if let Ok(real) = fs::canonicalize(path) {
        return Ok(real);
    }
    let mut current = path.to_path_buf();
    for _ in 0..max_depth {
        let meta = match fs::symlink_metadata(&current) {
            Ok(m) => m,
            Err(_) => return Ok(current),
        };
        if !meta.file_type().is_symlink() {
            return Ok(current);
        }
        let target = fs::read_link(&current)
            .with_context(|| format!("reading link {}", current.display()))?;
        current = if target.is_absolute() {
            target
        } else {
            current.parent().unwrap_or_else(|| Path::new(".")).join(target)
        };
    }
    bail!("too many levels of symbolic links at {}", path.display());
}

pub fn atomic_write_preserving_links(target_path: &Path, content: &[u8]) -> Result<()> {
    // Retain link target if it is a symlink
    let target_physical = if fs::symlink_metadata(target_path)
        .map(|m| m.file_type().is_symlink())
        .unwrap_or(false)
    {
        resolve_symlink_bounded(target_path, 40)?
    } else {
        target_path.to_path_buf()
    };

    let parent = target_physical
        .parent()
        .filter(|p| !p.as_os_str().is_empty())
        .unwrap_or_else(|| Path::new("."));
    fs::create_dir_all(parent)
        .with_context(|| format!("creating directory {}", parent.display()))?;

    let seq = TEMP_SEQUENCE.fetch_add(1, Ordering::Relaxed);
    let tmp_path = parent.join(format!(
        ".tmp-{}-{seq}.swap",
        std::process::id()
    ));

    let write_res = (|| -> Result<()> {
        let mut file = OpenOptions::new()
            .write(true)
            .create_new(true)
            .open(&tmp_path)
            .with_context(|| format!("creating temp file {}", tmp_path.display()))?;
        file.write_all(content)
            .with_context(|| format!("writing temp file {}", tmp_path.display()))?;
        file.flush()
            .with_context(|| format!("flushing temp file {}", tmp_path.display()))?;
        file.sync_all()
            .with_context(|| format!("syncing temp file {}", tmp_path.display()))?;
        Ok(())
    })();

    if let Err(e) = write_res {
        let _ = fs::remove_file(&tmp_path);
        return Err(e);
    }

    if let Err(e) = fs::rename(&tmp_path, &target_physical) {
        let _ = fs::remove_file(&tmp_path);
        return Err(e).with_context(|| {
            format!(
                "renaming {} to {}",
                tmp_path.display(),
                target_physical.display()
            )
        });
    }

    Ok(())
}
```

**NEGATIVE CONSTRAINT**:
```rust
// ANTI-PATTERN: Direct rename onto path without symlink evaluation
pub fn unsafe_atomic_write(target: &Path, content: &[u8]) {
    let tmp = target.with_extension("tmp");
    std::fs::write(&tmp, content).unwrap();
    // DEFECT: If `target` is a symlink pointing to ~/dotfiles/config.toml,
    // this replaces the symlink itself with a regular file, destroying dotfile sync!
    std::fs::rename(tmp, target).unwrap();
}
```

**VERIFICATION METHOD**:
Create a temporary symlink pointing to a target file. Execute the write function with modified content. Assert via `fs::symlink_metadata` that the original path remains a symlink, its target path receives the updated bytes, and that circular symlinks (`a -> b -> a`) fail with an explicit "too many levels" error at iteration 40 without hanging the thread.

---

### 2. Windows npm Wrapper Bypass for Multiline Argument Passing
**RULE**:
On Windows platforms, when invoking executable commands installed via Node.js/npm (which are generated as `cmd-shim` `.cmd` batch scripts), the process orchestrator MUST NOT invoke the `.cmd` wrapper when arguments may contain newline characters (`\n` or `\r\n`). Instead, the runtime MUST parse the `.cmd` launcher, verify that it matches standard npm boilerplate, extract the target underlying JS file or direct native `.exe`, and spawn `node.exe <target.js>` or `<target.exe>` directly.

**WHY**:
The Windows Command Processor (`cmd.exe`) and the Windows argument quoting conventions in the C runtime (`CommandLineToArgvW`) cannot serialize or deserialize multiline string arguments safely across `.bat` / `.cmd` boundaries. Standard Rust `std::process::Command` will fail or strip newlines when passing arguments containing line breaks to batch files. Prompts, LLM instruction blocks, and git commits containing newlines will be truncated or rejected with syntax errors if routed through `bin.cmd`.

**WHEN TO APPLY**:
Subprocess execution layers on Windows that orchestrate command-line tools installed via npm/yarn/pnpm (e.g., Claude Code CLI, Gemini CLI, Grok CLI, OpenCode).

**VERIFIED IMPLEMENTATION PATTERN**:
```rust
use std::path::{Path, PathBuf};
use std::sync::OnceLock;
use regex::Regex;

const NPM_SHIM_LINES: &[&str] = &[
    "@ECHO off",
    "GOTO start",
    ":find_dp0",
    "SET dp0=%~dp0",
    "EXIT /b",
    ":start",
    "SETLOCAL",
    "CALL :find_dp0",
    "IF EXIST \"%dp0%\\node.exe\" (",
    "SET \"_prog=%dp0%\\node.exe\"",
    ") ELSE (",
    "SET \"_prog=node\"",
    "SET PATHEXT=%PATHEXT:;.JS;=%",
    ")",
];

pub fn resolve_direct_launcher(path: &Path) -> Vec<String> {
    if !cfg!(windows) {
        return vec![path.display().to_string()];
    }
    npm_launch(path).unwrap_or_else(|| vec![path.display().to_string()])
}

fn npm_launch(path: &Path) -> Option<Vec<String>> {
    static LAUNCH_RE: OnceLock<Option<Regex>> = OnceLock::new();
    let is_cmd = path
        .extension()
        .and_then(|e| e.to_str())
        .is_some_and(|e| e.eq_ignore_ascii_case("cmd"));
    if !is_cmd {
        return None;
    }
    let text = std::fs::read_to_string(path).ok()?;
    let launch = LAUNCH_RE
        .get_or_init(|| {
            Regex::new(
                r#"(?i)^(?:endLocal & goto #_undefined_# 2>NUL \|\| title %COMSPEC% & "%_prog%"\s+"%dp0%\\(?P<js>[^"%]+\.[cm]?js)"|"%dp0%\\(?P<exe>[^"%]+\.exe)")\s+%\*$"#,
            ).ok()
        })
        .as_ref()?;

    let mut found = None;
    for line in text.lines().map(str::trim).filter(|l| !l.is_empty()) {
        if let Some(caps) = launch.captures(line) {
            if found.is_some() {
                return None; // Non-standard or multi-command script
            }
            let script = caps.name("js");
            found = Some((script.is_some(), script.or(caps.name("exe"))?.as_str().to_string()));
        } else if !NPM_SHIM_LINES.iter().any(|t| t.eq_ignore_ascii_case(line)) {
            return None; // Tampered or custom batch script
        }
    }

    let (is_script, rel) = found?;
    let dir = path.parent()?;
    let target = rel
        .split('\\')
        .filter(|part| !part.is_empty())
        .fold(dir.to_path_buf(), |p, part| p.join(part));

    if !target.is_file() {
        return None;
    }
    if !is_script {
        return Some(vec![target.display().to_string()]);
    }

    let local_node = dir.join("node.exe");
    let node_bin = if local_node.is_file() {
        local_node
    } else {
        PathBuf::from("node")
    };

    Some(vec![node_bin.display().to_string(), target.display().to_string()])
}
```

**NEGATIVE CONSTRAINT**:
```rust
// ANTI-PATTERN: Blindly spawning CLI binary on Windows via PATH resolution
pub fn execute_agent_prompt(binary: &Path, prompt_with_newlines: &str) {
    // DEFECT: If binary resolves to `claude.cmd`, Windows cmd.exe fails to parse
    // arguments containing newlines; the command crashes or strips subsequent lines.
    std::process::Command::new(binary)
        .arg("-p")
        .arg(prompt_with_newlines)
        .spawn()
        .unwrap();
}
```

**VERIFICATION METHOD**:
Provide a test harness on Windows that writes an npm `.cmd` wrapper around a Node.js fixture script. Call `resolve_direct_launcher`, and invoke the resulting command vector with a multiline string: `"line 1\nline 2\nline 3"`. Assert that stdout receives all 3 distinct lines intact without `cmd.exe` parser termination.

---

### 3. Graceful Broken-Pipe Presentation Sink Invariant
**RULE**:
Command-line interfaces and logging pipelines that stream events to standard output MUST NOT use bare `println!()` or unhandled `writeln!(std::io::stdout())` macros. All console stream writers MUST trap `std::io::ErrorKind::BrokenPipe` and terminate or suppress console output quietly without triggering an unhandled panic, unwinding abort, or exit status code != 0.

**WHY**:
Standard Unix composition utilities (`head`, `sed`, `grep -q`) close standard input once their read quota or condition is satisfied. When a downstream consumer closes the pipe, the upstream process receives `EPIPE` (on Unix) or broken pipe error on stdout. A raw Rust `println!()` panics upon encountering `ErrorKind::BrokenPipe`, displaying a stack trace and exiting abnormally, which breaks automated shell pipelines and cron jobs.

**WHEN TO APPLY**:
All CLI tools, log replayers, and event monitors that write to stdout/stderr.

**VERIFIED IMPLEMENTATION PATTERN**:
```rust
use std::io::{self, Write};

#[macro_export]
macro_rules! safe_println {
    () => {
        let _ = $crate::ui::safe_print("\n");
    };
    ($($arg:tt)*) => {
        let _ = $crate::ui::safe_print(&format!($($arg)*));
        let _ = $crate::ui::safe_print("\n");
    };
}

pub fn safe_print(s: &str) -> io::Result<()> {
    let mut out = io::stdout().lock();
    match out.write_all(s.as_bytes()) {
        Ok(()) => out.flush(),
        Err(e) if e.kind() == io::ErrorKind::BrokenPipe => {
            // Downstream consumer (e.g. `head -n 5`) closed the pipe.
            // Quietly suppress and return OK to allow caller to terminate gracefully.
            Ok(())
        }
        Err(e) => Err(e),
    }
}
```

**NEGATIVE CONSTRAINT**:
```rust
// ANTI-PATTERN: Unchecked println! in CLI event streaming loops
pub fn replay_events(events: &[Event]) {
    for e in events {
        // DEFECT: Panics with "failed printing to stdout: Broken pipe"
        // when executed in shell pipelines like: `tool replay | head -n 3`
        println!("{}: {}", e.kind, e.msg);
    }
}
```

**VERIFICATION METHOD**:
Run an integration test spawning the compiled binary piped into a subprocess that reads 1 line and exits immediately:
`sleepytoken replay docs/demo-night | head -n 1`. Assert that the exit status code of the tool is 0 and stderr contains no panic trace.

---

## 3. Forensic Real Incidents & Production Patches

### Incident 1: Unhandled Clock Reset String Parsing Leads to Premature Agent Starvation (BUG-ST-01)
- **Context**: Quota and retry limit detection in `src/limits.rs`.
- **What Was Expected**: When an agent hits a rate limit and emits a reset message with a clock time (e.g., `retry at 3:05 PM`), the scheduler was expected to compute the target `DateTime<Local>` and pause the specific agent until 15:05.
- **What Actually Happened**: The regex pattern only recognized dated timestamps (e.g., `retry at 2026-12-14 09:00:05 UTC`) or specific phrasing (`resets?`, `reset at`, `try again at`). The phrasing `retry at 3:05 PM` failed to match the clock regex, fell back to `None`, and forced the agent into the coarse default `retry_minutes` (e.g., 45 minutes), causing either starvation or repeated hitting of active rate limits.
- **Evidence in Repo**: Commit `09abbcbe` / Merge `8d2ea957`. Files: `src/limits.rs`, `CHANGELOG.md`.
- **Root Cause**: Negative lookahead / prefix omissions in the token alternation list of the `CLOCK` regular expression. `try again at` was supported, but `retry at` was omitted from the clock alternation group.
- **Remediation Code Diff**:
```rust
@@ -180,7 +180,7 @@ pub fn parse_reset(text: &str, now: DateTime<Local>) -> Option<DateTime<Local>>
     let clock = re(
         &CLOCK,
-        r"(?i)(?:resets?|reset at|try again at|available at|until)\s+(?:on\s+)?(?:at\s+)?(?:(jan|feb|mar|apr|may|jun|jul|aug|sep|oct|nov|dec)[a-z]*\.?\s+(\d{1,2})(?:st|nd|rd|th)?(?:,?\s+(\d{4}))?,?\s+(?:at\s+)?)?(\d{1,2})(?::(\d{2}))?\s*([ap]\.?m\.?)?(?:\s*\(([^()\s]+)\)|\s+([a-z]+/[a-z0-9_+\-/]+)\b|\s+(utc|gmt|[ecmp][sd]?t)(?:([+-])(\d{1,2})(?::?(\d{2}))?)?\b)?",
+        r"(?i)(?:resets?|reset at|try again at|retry at|available at|until)\s+(?:on\s+)?(?:at\s+)?(?:(jan|feb|mar|apr|may|jun|jul|aug|sep|oct|nov|dec)[a-z]*\.?\s+(\d{1,2})(?:st|nd|rd|th)?(?:,?\s+(\d{4}))?,?\s+(?:at\s+)?)?(\d{1,2})(?::(\d{2}))?\s*([ap]\.?m\.?)?(?:\s*\(([^()\s]+)\)|\s+([a-z]+/[a-z0-9_+\-/]+)\b|\s+(utc|gmt|[ecmp][sd]?t)(?:([+-])(\d{1,2})(?::?(\\d{2}))?)?\b)?",
     )?;
```
- **Lesson**: Rate limit strings across external CLI tools undergo continuous conversational drift. Limit matchers must test both semantic variants ("try again at", "retry at", "resets at") and have automated unit test fixtures covering every known provider output variant.

---

### Incident 2: Grok Build Limit Misclassification and Session Directory Over-Harvesting (BUG-ST-02)
- **Context**: Grok integration in `src/agents.rs` and `src/sources/sessions.rs`.
- **What Was Expected**: Grok Build errors on rate limiting should be captured as transient quota limits, putting Grok to sleep until reset. Only user-prompt ideas should be mined from Grok's session logs.
- **What Actually Happened**: Grok limits (`reached your free grok build usage limit`, `usage balance exhausted`) were classified as general agent task crashes. Furthermore, session mining recursively scanned `~/.grok`, causing plugin JSON configurations and memtrace memory dump logs to be erroneously parsed as user session ideas, generating nonsensical tasks.
- **Evidence in Repo**: Commit `88bf87bb` (PR #696). Files: `src/agents.rs`, `src/limits.rs`, `src/sources/sessions.rs`.
- **Root Cause**: Unconstrained session file pattern (`~/.grok` recursively for all `.json` and `.jsonl`) combined with missing limit patterns specific to xAI's `grok-build` CLI output. Furthermore, Grok Build's `prompt_history.jsonl` interleaved bash command executions without explicit role fields (`user`/`assistant`).
- **Remediation Code Diff**:
```rust
// In src/agents.rs:
-        limits: &[],
-        sessions: &[("~/.grok", &["json", "jsonl"], None)],
+        limits: &[
+            r"(?i)reached your free grok build usage limit",
+            r"(?i)grok build usage balance exhausted",
+            r"(?im)^\s*(?:error:\s*)?you['’]ve hit (?:the rate limit for your plan|your team['’]s api rate limit)",
+        ],
+        sessions: &[("~/.grok/sessions", &["jsonl"], Some("prompt_history.jsonl"))],

// In src/sources/sessions.rs:
@@ -373,6 +374,20 @@ pub(super) fn absorb(value: &Value, session: &mut Session, depth: usize) {
     match value {
         Value::Object(map) => {
+            // Grok Build's `prompt_history.jsonl`: one user turn per line, no role field.
+            if let Some(prompt) = map.get("prompt").and_then(Value::as_str)
+                && map.get("is_bash").and_then(Value::as_bool) == Some(false)
+                && map.contains_key("session_id")
+            {
+                let clean = clean_text(prompt);
+                if !clean.is_empty()
+                    && session.users.len() < 200
+                    && session.users.last() != Some(&clean)
+                {
+                    session.users.push(clean);
+                }
+                return;
+            }
```
- **Lesson**: Agent session logs rarely adhere to OpenAI schema standards. Mining engines must validate schemas structurally: restrict search directories tightly (e.g., `~/.grok/sessions`), filter command executions (`is_bash: false`), and de-duplicate adjacent inputs.

---

### Incident 3: Orphaned Agent Process Trees on Windows Platform (BUG-ST-03)
- **Context**: Child process lifecycle management in `src/runner.rs`.
- **What Was Expected**: When a deadline expires, a user cancels via Ctrl-C, or an agent hits its memory/time limit, all processes spawned by the agent (including nested bash shells, compilers, test runners, and node workers) must be terminated immediately.
- **What Actually Happened**: On Unix, process termination used `kill(-pid, SIGTERM)` against the process group. On Windows, calling `child.kill()` only terminated the direct parent process. Compilers and tools spawned by the agent remained running indefinitely in the background, locking files and exhausting CPU/RAM overnight.
- **Evidence in Repo**: Issue #13: "Stop the agent's whole process tree on Windows". Fixed via Win32 Job Objects.
- **Root Cause**: Divergent platform semantics. Windows process termination (`TerminateProcess`) does not cascade down child process trees unless explicitly bound to a Win32 Job Object configured with `JOB_OBJECT_LIMIT_KILL_ON_JOB_CLOSE`.
- **Remediation Pattern**:
```rust
#[cfg(windows)]
pub fn assign_process_to_kill_on_close_job(child_handle: std::os::windows::io::RawHandle) -> windows_sys::Win32::Foundation::HANDLE {
    use windows_sys::Win32::System::JobObjects::*;
    unsafe {
        let job = CreateJobObjectW(std::ptr::null(), std::ptr::null());
        let mut info: JOBOBJECT_EXTENDED_LIMIT_INFORMATION = std::mem::zeroed();
        info.BasicLimitInformation.LimitFlags = JOB_OBJECT_LIMIT_KILL_ON_JOB_CLOSE;
        SetInformationJobObject(
            job,
            JobObjectExtendedLimitInformation,
            &info as *const _ as *const _,
            std::mem::size_of::<JOBOBJECT_EXTENDED_LIMIT_INFORMATION>() as u32,
        );
        AssignProcessToJobObject(job, child_handle as _);
        job
    }
}
```
- **Lesson**: Subprocess wrappers on Windows MUST assign child processes to a kernel Job Object with `KILL_ON_JOB_CLOSE` immediately upon spawning to prevent rogue child leaks.

---

### Incident 4: UTF-8 Byte Order Mark (BOM) Configuration Parsing Crash (BUG-ST-04)
- **Context**: Configuration loading in `src/config.rs`.
- **What Was Expected**: Users configuring `config.toml` from Windows PowerShell 5.1 should have their configuration parsed seamlessly.
- **What Actually Happened**: PowerShell 5.1's `Set-Content -Encoding UTF8` automatically prepends a 3-byte UTF-8 Byte Order Mark (`0xEF, 0xBB, 0xBF` / `\u{feff}`). When `toml::from_str` parsed the raw file string, it crashed immediately with a syntax error at byte 0.
- **Evidence in Repo**: Commit `88bf87bb` changelog record: *"A config.toml that starts with a byte order mark, as PowerShell 5.1 writes UTF-8 with Set-Content -Encoding UTF8, still loads. Before, parsing failed on the mark."*
- **Root Cause**: TOML specification strictly mandates standard UTF-8 without BOM. Standard Rust strings preserve `\u{feff}`, which standard TOML deserializers treat as an invalid token outside comments/strings.
- **Remediation Code Diff**:
```rust
@@ -176,6 +176,8 @@ impl Config {
         let text = std::fs::read_to_string(&path)
             .with_context(|| format!("reading {}", path.display()))?;
+        // PowerShell 5.1's `Set-Content -Encoding UTF8` puts a byte order mark first.
+        let text = text.strip_prefix('\u{feff}').unwrap_or(&text);
         toml::from_str(text).with_context(|| format!("parsing {}", path.display()))
```
- **Lesson**: Any system ingesting configuration or source files written on Windows must explicitly strip the Unicode BOM `\u{feff}` before passing strings to schema parsers.

---

### Incident 5: Broken-Pipe Panic During Log Replay (BUG-ST-05)
- **Context**: Streaming log playback in `src/events.rs`.
- **What Was Expected**: Executing `sleepytoken replay <log> | head -n 3` should cleanly print the first three lines and exit cleanly.
- **What Actually Happened**: Printing the fourth event caused `println!` to encounter an `EPIPE` error on standard output, terminating the process with an unhandled panic: `fatal runtime error: failed printing to stdout: Broken pipe`.
- **Evidence in Repo**: Closed Issue #15: "`sleepytoken replay | head` pan

## 3. Application to AI-Builder-Brain Project Construction
- **Applied Blueprints**: `astro-tailwind-v4`, `fullstack-ai-saas`, `universal-native-factory`
- **Regression Shield**: Prevents architectural drift across construction cycles.
