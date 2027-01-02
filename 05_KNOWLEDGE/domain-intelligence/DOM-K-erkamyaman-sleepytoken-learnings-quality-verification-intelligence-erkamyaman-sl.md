# Domain K — Quality & Verification Intelligence: Quality & Verification Intelligence: erkamyaman-sleepytoken-learnings Core Invariants

<!-- PROVENANCE_START
{
  "source_repository": "erkamyaman-sleepytoken-learnings",
  "source_url": "unknown",
  "source_version": "HEAD",
  "license": "Open-Source",
  "timestamp": "2027-01-02T08:28:57.730Z",
  "ai_provider": "universal-multi-artifact-distributor",
  "generator_version": "2.0.0-universal",
  "learning_id": "LEARN-EVO-erkamyaman-sleepytoken-learnings",
  "canonical_classification": "domain_intelligence"
}
PROVENANCE_END -->
> **Provenance**: Harvested from [erkamyaman-sleepytoken-learnings](unknown) (Revision: `HEAD`).  
> **License**: Open-Source | **Timestamp**: `2027-01-02T08:28:57.730Z`  
> **Learning ID**: `LEARN-EVO-erkamyaman-sleepytoken-learnings`


## 1. Domain Taxonomy & Context
- **Canonical Domain**: Domain K (Quality & Verification Intelligence)
- **Secondary Corroborating Domains**: H (Technical Construction Intelligence), G (Architecture Intelligence), M (Feedback & Evolution Intelligence), D (Research & Knowledge Intelligence), I (Content & Information Intelligence), J (Search & Distribution Intelligence), A (Human & Need Intelligence)
- **Confidence Rating**: 56%

## 2. Core Domain Invariants & Discovered Laws
The following architectural invariants have been empirically discovered and recorded from erkamyaman-sleepytoken-learnings:

> **Canonical Learning Artifact**: `07_PROJECT_LEARNING/erkamyaman-sleepytoken-learnings.md`  
> **Source**: github ([https://github.com/erkamyaman/sleepytoken](https://github.com/erkamyaman/sleepytoken))  
> **Source Version**: `53d09fa0`  
> **License**: MIT  
> **Synthesized By**: google-gemini-cloud-agent  
> **Timestamp**: 2027-01-02T08:24:53.577Z  
> **Learning ID**: `learn-github-erkamyaman-sleepytoken`  
> **Pipeline Version**: `2.0.0`  
> **Status**: VERIFIED_EMPIRICAL_INTELLIGENCE  
> **Data Governance**: CLASSIFICATION: PUBLIC. Sanitized against PII/secrets.  
> **Policy Invariant**: Strictly for engineering retrieval and architecture documentation. Distillation prohibited.  

---

# Project Learning Record (Full-Spectrum Forensic Harvest): erkamyaman/sleepytoken

---

## 1. Executive Forensic Architecture & System Mechanics

`sleepytoken` is an autonomous local daemon written in Rust (2024 edition) engineered to exploit the unutilized quota margins of commercial LLM agent subscriptions (Claude Pro/Max, ChatGPT Plus/Codex, Gemini, Grok, Cursor, Copilot) during overnight downtime. Subscription quotas reset on fixed schedules (e.g., 5-hour rolling windows or midnight resets). Quota left unspent at reset time is permanently lost. `sleepytoken` continuously harvests unfinished ideas, markdown notes, task trackers, and agent session history, prioritizes candidates via weighted deterministic scoring, sandboxes independent sub-agents, and drives them until quota exhaustion or wake-time cutoff.

```
                      +------------------------------------------+
                      |         sleepytoken Daemon (Rust)         |
                      +--------------------+---------------------+
                                           |
                  +------------------------+------------------------+
                  |                                                 |
                  v                                                 v
   +------------------------------+                  +------------------------------+
   |   Idea Mining & Extraction   |                  |   Host & Power Invariants    |
   | - Sessions: JSONL, Zstd, DB  |                  | - macOS: caffeinate -i -w    |
   | - Notes: Markdown, Org-mode  |                  | - Linux: systemd-inhibit     |
   | - Trackers: GitHub / Git     |                  | - Win: SetThreadExecState    |
   +--------------+---------------+                  +------------------------------+
                  |
                  v
   +------------------------------+
   |    Ranked Scoring Engine     |
   | - Redaction of Secrets       |
   | - Emphasis Stripping         |
   | - Recency / Repetition Weight|
   +--------------+---------------+
                  |
                  v
   +------------------------------+
   |   Orchestration & Sandbox    |
   | - Multi-agent Process Tree   |
   | - POSIX PGID / Win JobObject |
   | - Strict Disallowed Tools    |
   |   (push/publish blocked)     |
   +--------------+---------------+
                  |
                  v
   +------------------------------+
   | Limit Detection & Handoff    |
   | - Regex Reset Timestamp Eval |
   | - State Serialization        |
   | - Morning Report (HTML/PDF)  |
   +------------------------------+
```

### Architectural Subsystems and Boundaries

1. **Host Power Assertion Subsystem (`src/awake.rs`)**:
   Prevents OS sleep and idle transitions during execution without root privileges. Uses RAII wrappers around OS-specific primitives:
   - **macOS**: Spawns `caffeinate -i -w <PID>`.
   - **Linux**: Spawns `systemd-inhibit --what=idle:sleep --mode=block` running a polling loop (`while kill -0 "$1"; do sleep 5; done`).
   - **Windows**: Spawns a dedicated OS thread executing `SetThreadExecutionState(ES_CONTINUOUS | ES_SYSTEM_REQUIRED)` via `windows-sys`, joining and dropping to `ES_CONTINUOUS` on shutdown.

2. **Source Ingestion & Parsing Subsystem (`src/sources/*`, `src/ideas.rs`)**:
   Ingests structured and unstructured data across disparate agent formats:
   - Parses Claude (`.jsonl`), Codex (`.jsonl` and `.zst` compressed via `ruzstd`), Gemini/Antigravity (`.jsonl`), Goose (`sessions.db` via `rusqlite`), and OpenCode (`opencode.db` / JSON).
   - Ingests markdown notes (Obsidian/Logseq) and code repositories (scanning for TODO/FIXME comments and untracked branches).
   - Enforces zero-leak security via comprehensive regex secret redaction before ideas enter prompt contexts.

3. **Autonomous Agent Harness & Sandbox Engine (`src/runner.rs`, `src/agents.rs`)**:
   Manages command synthesis, environment isolation, tool permissions, and lifetime management:
   - Injects hard-coded safety flags (e.g., blocking `git push`, `gh *`, `npm publish`, `cargo publish`).
   - Resolves npm shim execution hazards on Windows by circumventing `.cmd` batch wrappers through direct `node.exe` or target binary invocation.
   - Enforces process isolation via POSIX process groups (`kill(-pgid, SIGTERM)`) and Windows Job Objects (`JOB_OBJECT_LIMIT_KILL_ON_JOB_CLOSE`).

4. **Rate Limit Detection & Timezone Harmonizer (`src/limits.rs`)**:
   Parses natural language and structured error strings emitted by LLM agent CLIs on standard error/out:
   - Matches regex patterns for reset boundaries (e.g., `resets at 14:30 America/New_York`, `resets 3pm UTC`, `retry at 09:00 PT`).
   - Resolves civil time offsets, daylight saving transitions, and ambiguous abbreviations to construct concrete local deadlines (`DateTime<Local>`).

5. **Telemetry & Crash-Resilient Event Logging (`src/events.rs`)**:
   Append-only structured logging (`events.jsonl`) with ANSI-escape stripping. Tolerates broken pipes (`SIGPIPE` / `ErrorKind::BrokenPipe`) when piped to downstream utilities (e.g., `head -n 3`), preventing terminal panics.

---

## 2. Net-New Universal Engineering Rules (Candidates for Master Brain)

### 1. Windows NPM Shim Bypass for CLI Interprocess Spawning
**RULE**:
When spawning a Node.js CLI tool on Windows from a native parent process (such as Rust, Go, or C++), the system MUST NOT directly invoke the npm-generated `.cmd` batch shim (`<tool>.cmd`). The parent process MUST parse the shim's target and invoke `node.exe <target.js>` or the underlying native `.exe` binary directly.

**WHY**:
Windows batch file interpreters (`cmd.exe`) cannot safely handle multiline arguments or control characters passed via standard process execution APIs without severe escaping corruption or silent argument truncation. Passing multi-line prompt buffers or structured payloads to a `.cmd` wrapper fails or results in premature termination. Furthermore, invoking a `.cmd` wrapper spawns an intermediary shell process that breaks job-level signal transmission and process group tracking.

**WHEN TO APPLY**:
Any cross-platform process runner executing CLI tools installed via `npm install -g` or `npx` on Windows hosts.

**VERIFIED IMPLEMENTATION PATTERN**:
```rust
use std::path::{Path, PathBuf};
use std::sync::OnceLock;
use regex::Regex;

pub fn resolve_npm_launcher(path: &Path) -> Vec<String> {
    if !cfg!(windows) {
        return vec![path.display().to_string()];
    }
    
    let is_cmd = path
        .extension()
        .and_then(|e| e.to_str())
        .is_some_and(|e| e.eq_ignore_ascii_case("cmd"));
    if !is_cmd {
        return vec![path.display().to_string()];
    }

    // Read the batch shim with a strict size cap to prevent DOS
    let Ok(bytes) = std::fs::read(path) else {
        return vec![path.display().to_string()];
    };
    if bytes.len() > 64 * 1024 {
        return vec![path.display().to_string()];
    }
    let Ok(text) = std::str::from_utf8(&bytes) else {
        return vec![path.display().to_string()];
    };

    static LAUNCH: OnceLock<Option<Regex>> = OnceLock::new();
    let re = LAUNCH.get_or_init(|| {
        Regex::new(
            r#"(?i)^(?:endLocal & goto #_undefined_# 2>NUL \|\| title %COMSPEC% & "%_prog%"\s+"%dp0%\\(?P<js>[^"%]+\.[cm]?js)"|"%dp0%\\(?P<exe>[^"%]+\.exe)")\s+%\*$"#,
        ).ok()
    });

    let Some(launch_re) = re.as_ref() else {
        return vec![path.display().to_string()];
    };

    for line in text.lines().map(str::trim).filter(|l| !l.is_empty()) {
        if let Some(caps) = launch_re.captures(line) {
            let dir = match path.parent() {
                Some(p) => p,
                None => continue,
            };
            
            if let Some(js_match) = caps.name("js") {
                let target = js_match.as_str().split('\\').fold(dir.to_path_buf(), |p, c| p.join(c));
                if target.is_file() {
                    let local_node = dir.join("node.exe");
                    let node_bin = if local_node.is_file() {
                        local_node.display().to_string()
                    } else {
                        "node".to_string()
                    };
                    return vec![node_bin, target.display().to_string()];
                }
            } else if let Some(exe_match) = caps.name("exe") {
                let target = exe_match.as_str().split('\\').fold(dir.to_path_buf(), |p, c| p.join(c));
                if target.is_file() {
                    return vec![target.display().to_string()];
                }
            }
        }
    }
    vec![path.display().to_string()]
}
```

**NEGATIVE CONSTRAINT**:
```rust
// ANTI-PATTERN: Direct invocation of .cmd wrappers with multiline prompt inputs.
// On Windows, std::process::Command spawning a batch script with newlines fails or crashes cmd.exe.
let mut cmd = std::process::Command::new("claude.cmd");
cmd.arg("-p").arg(multiline_prompt_containing_newlines);
cmd.spawn()?; // FAILS: Multi-line argument mangled or rejected by Windows CLI parser.
```

**VERIFICATION METHOD**:
Verify with an automated unit test on Windows asserting that an npm `.cmd` shim pointing to a target JS file returns `["node.exe", "<absolute-path-to-script>.js"]`:
```rust
#[test]
#[cfg(windows)]
fn verify_npm_launcher_resolution() {
    let temp = tempfile::tempdir().unwrap();
    let shim = temp.path().join("tool.cmd");
    let script = temp.path().join("index.js");
    std::fs::write(&script, b"console.log('test');").unwrap();
    let shim_content = format!(
        "@ECHO off\r\n\"%dp0%\\\\node.exe\" \"%dp0%\\\\index.js\" %*\r\nendLocal & goto #_undefined_# 2>NUL || title %COMSPEC% & \"%_prog%\"  \"%dp0%\\index.js\" %*\r\n"
    );
    std::fs::write(&shim, shim_content).unwrap();
    let result = resolve_npm_launcher(&shim);
    assert_eq!(result.len(), 2);
    assert!(result[0].ends_with("node") || result[0].ends_with("node.exe"));
    assert_eq!(PathBuf::from(&result[1]), script);
}
```

---

### 2. Time-Zone Greedy Lookahead Disambiguation for AM/PM Matchers
**RULE**:
When parsing civil clock times accompanied by alphanumeric timezone identifiers using regular expressions, an ambiguous period token (e.g., `am` or `pm`) MUST NOT match against the prefix of an alphanumeric timezone or continent name (such as `America/New_York` or `amendments`). The regex MUST enforce boundary constraints where `am` followed by five or more characters is treated as an arbitrary identifier rather than an ante-meridiem marker.

**WHY**:
Without boundary length caps or strict negative lookahead, a non-delimited or weakly delimited regex will match the `Am` of `America` as the period `am`. In 24-hour time notations (e.g., `12:30 America/New_York`), `12:30` combined with the falsely matched `am` causes 12:30 PM to be transformed into `00:30`, corrupting scheduler timelines by exactly 12 hours.

**WHEN TO APPLY**:
Natural language and unstructured log parsers extracting timestamp/duration resets from free-form LLM error output.

**VERIFIED IMPLEMENTATION PATTERN**:
```rust
use regex::Regex;

// Matches 12-hour or 24-hour times followed by optional zone designations.
// `am` is constrained: either `p.m.`/`a.m.`, non-word-boundary `\Bam`, or `am` followed by at most
// 4 characters (allowing timezone tags like `amCEST`, but rejecting `America/New_York`).
pub fn construct_clock_regex() -> Result<Regex, regex::Error> {
    Regex::new(
        r"(?i)(?:resets?|reset at|retry at)\s+(\d{1,2})(?::(\d{2}))?(?:\s*(p\.?m\.?|\Ba\.?m\.?|a\.?m(?:\.|[a-z]{0,4}\b)))?(?:\s*\(?([a-z]+/[a-z0-9_+\-/]+|[a-z]{1,5}(?:[+-]\d{1,2}(?::?\d{2})?)?)\)?)?"
    )
}
```

**NEGATIVE CONSTRAINT**:
```rust
// ANTI-PATTERN: Greedy period matcher capturing prefixes of timezones.
// Here `([ap]\.?m\.?)?` lazily or greedily matches `Am` in `America/New_York`.
let bad_re = Regex::new(
    r"(?i)resets? at (\d{1,2})(?::(\d{2}))?\s*([ap]\.?m\.?)?\s*([a-z]+/[a-z0-9_+\-/]+)?"
).unwrap();
let caps = bad_re.captures("resets at 12:30 America/New_York").unwrap();
// caps[3] incorrectly yields "Am"!
// 12:30 parsed with "am" becomes 00:30 (midnight instead of noon).
```

**VERIFICATION METHOD**:
Property test asserting that `12:30 America/New_York` never produces an hour component of `0`:
```rust
#[test]
fn test_no_america_am_collision() {
    let re = construct_clock_regex().unwrap();
    let text = "resets at 12:30 America/New_York";
    let caps = re.captures(text).expect("Must match input");
    let period = caps.get(3).map(|m| m.as_str());
    assert_eq!(period, None, "Prefix of 'America' must not be captured as 'am'");
}
```

---

### 3. Fault-Tolerant CLI Pipeline Stdout Drainage
**RULE**:
When implementing streaming output or logging engines in CLI applications, writes to `std::io::Stdout` MUST NOT use panicking macros like `println!` or `flush().unwrap()`. Output layers MUST handle `std::io::ErrorKind::BrokenPipe` by quietly terminating emission loops without panicking or bubbling unhandled errors.

**WHY**:
In Unix and POSIX-compliant environments, piping a CLI tool's output to consumers that terminate early (such as `head -n 3`, `grep -q`, or pager utilities) causes the operating system to close the reading end of the anonymous pipe. Subsequent writes to the closed file descriptor trigger `SIGPIPE` or return `EPIPE` (`ErrorKind::BrokenPipe`). Using `println!` in Rust triggers an unconditional thread panic: `fatal runtime error: failed printing to stdout: Broken pipe`.

**WHEN TO APPLY**:
All CLI utilities emitting records, logs, replays, or summaries to standard output.

**VERIFIED IMPLEMENTATION PATTERN**:
```rust
use std::io::{self, Write};

#[macro_export]
macro_rules! safe_println {
    () => {
        let _ = writeln!(::std::io::stdout());
    };
    ($($arg:tt)*) => {{
        let stdout = ::std::io::stdout();
        let mut handle = stdout.lock();
        if let Err(e) = writeln!(handle, $($arg)*) {
            if e.kind() == ::std::io::ErrorKind::BrokenPipe {
                // Pipe consumer has disconnected; terminate cleanly.
                ::std::process::exit(0);
            }
        }
    }};
}
```

**NEGATIVE CONSTRAINT**:
```rust
// ANTI-PATTERN: Direct reliance on unhandled standard output writes.
pub fn log_event(event: &str) {
    // If receiver terminates (e.g. `sleepytoken replay | head -n 1`), this line panics.
    println!("{event}");
    std::io::stdout().flush().unwrap(); // PANIC: Broken pipe
}
```

**VERIFICATION METHOD**:
Verify via integration harness executing binary output piped into an early-exiting subprocess:
```bash
cargo build --release
./target/release/sleepytoken replay docs/demo-night | head -n 1
# Verify exit status code is 0, not 101 or 141 (SIGPIPE crash)
echo $?
```

---

## 3. Forensic Real Incidents & Production Patches

### Incident 1: America Timezone Stripping Corrupting 12-Hour Reset Boundary (BUG-ST-01)
- **Context**: `src/limits.rs`, rate limit duration evaluation.
- **What Was Expected**: `resets at 12:30 America/New_York` should parse as 12:30 (afternoon) in the `America/New_York` IANA timezone, yielding an absolute local timestamp matching noon + 30m.
- **What Actually Happened**: The regex token `([ap]\.?m\.?)?` greedily matched the initial substring `Am` in `America/New_York`. This had two catastrophic consequences:
  1. The remaining string `erica/New_York` failed the IANA timezone validator (`[a-z]+/[a-z0-9_+\-/]+`), discarding the timezone entirely and falling back to the host's machine time.
  2. The captured `Am` caused 12-hour clock logic to treat 12:30 as AM, transforming `12:30` into `00:30` (midnight). Schedulers prematurely resumed or delayed jobs by 12 hours.
- **Evidence in Repo**: Commit `f567ab9d`, PR #712 (`fix/clock-24h-zone`). Tests added: `a_24_hour_clock_reset_is_read_in_the_zone_it_names` and `a_word_that_starts_with_am_is_not_am`.
- **Root Cause**: The regex lacked word boundaries and lookahead constraints on the meridian marker `[ap]\.?m\.?`, allowing partial token matching across word boundaries into following identifiers.
- **Remediation Code Diff**:
```rust
// File: src/limits.rs
@@ -180,3 +180,3 @@ pub fn parse_reset(text: &str, now: DateTime<Local>) -> Option<DateTime<Local>>
-        r"(?i)(?:resets?|reset at|try again at|retry at|available at|until)\s+(?:on\s+)?(?:at\s+)?(?:(jan|feb|mar|apr|may|jun|jul|aug|sep|oct|nov|dec)[a-z]*\.?\s+(\d{1,2})(?:st|nd|rd|th)?(?:,?\s+(\d{4}))?,?\s+(?:at\s+)?)?(\d{1,2})(?::(\d{2}))?\s*([ap]\.?m\.?)?(?:\s*\(([^()\s]+)\)|\s+([a-z]+/[a-z0-9_+\-/]+)\b|\s+(utc|gmt|[ecmp][sd]?t)(?:([+-])(\d{1,2})(?::?(\d{2}))?)?\b)?",
+        r"(?i)(?:resets?|reset at|try again at|retry at|available at|until)\s+(?:on\s+)?(?:at\s+)?(?:(jan|feb|mar|apr|may|jun|jul|aug|sep|oct|nov|dec)[a-z]*\.?\s+(\d{1,2})(?:st|nd|rd|th)?(?:,?\s+(\d{4}))?,?\s+(?:at\s+)?)?(\d{1,2})(?::(\d{2}))?(?:\s*(p\.?m\.?|\Ba\.?m\.?|a\.?m(?:\.|[a-z]{0,4}\b)))?(?:\s*\(([^()\s]+)\)|\s+([a-z]+/[a-z0-9_+\-/]+)\b|\s*(utc|gmt|z|[ecmp][sd]?t)(?:([+-])(\d{1,2})(?::?(\\d{2}))?)?\b)?",
```
- **Lesson**: Substring matchers for civil calendar abbreviations must explicitly guard against boundary bleed into adjacent geographic names and natural language tokens.

---

### Incident 2: Trailing `.git` Suffix Bypassing Issue Blacklist (BUG-ST-02)
- **Context**: `src/sources/trackers.rs`, function `target_on`.
- **What Was Expected**: Config entries in `sources.skip_issues` specifying clone URLs like `me/app.git#12` or `https://github.com/me/app.git/issues/12` must match against issue candidate references extracted from git remotes and session logs (`me/app#12`).
- **What Actually Happened**: The issue parser strictly expected canonical repository names formatted as `owner/repo`. When a user configured a clone URL containing `.git`, the string `name` became `app.git`. The equality match failed, allowing blacklisted issues to be selected and executed during the night.
- **Evidence in Repo**: Commit `1d4dd069`, PR #708 (`fix/skip-issues-git-suffix`). Unit test `tests::skipped_on` verifying `me/app.git#12`.
- **Root Cause**: Failure to normalize git remote nomenclature by trimming the `.git` suffix before computing repo-issue tuple keys.
- **Remediation Code Diff**:
```rust
// File: src/sources/trackers.rs
@@ -166,2 +166,4 @@ fn target_on<'a>(entry: &'a str, active_host: &str) -> Option<(&'a str, u64)> {
     let (owner, name) = repo.split_once('/')?;
+    let name = name.trim_end_matches(".git");
+    let repo = &repo[..owner.len() + 1 + name.len()];
     let part = |p: &str| {
```
- **Lesson**: Repository entity identifiers must undergo canonical normalization (case-folding, suffix stripping, scheme stripping) prior to set membership comparisons.

---

### Incident 3: Trailing Slash in Issue Fragment Invalidating Issue Numbers (BUG-ST-03)
- **Context**: `src/sources/trackers.rs`, function `target_on`.
- **What Was Expected**: Entries in `sources.skip_issues` written with a trailing slash (e.g., `me/app#12/`) should resolve to repository `me/app` and issue number `12`.
- **What Actually Happened**: The numeric parser invoked `.parse::<u64>()` on `"12/"`. The ASCII digit validation check succeeded on raw slices or failed downstream, returning `None`. The entry was discarded as invalid, causing the skip filter to silently drop the restriction.
- **Evidence in Repo**: Commit `23e3dab6`, PR #707 (`fix/skip-issues-number-slash`).
- **Root Cause**: Missing boundary sanitizer prior to numeric parsing on input originating from browser URL copy actions or formatted lists.
- **Remediation Code Diff**:
```rust
// File: src/sources/trackers.rs
@@ -171,2 +171,3 @@ fn target_on<'a>(entry: &'a str, active_host: &str) -> Option<(&'a str, u64)> {
             && p.chars()
                 .all(|c| c.is_ascii_alphanumeric() || "-_.".contains(c))
     };
+    let number = number.trim_end_matches('/');
     let digits = number.bytes().all(|b| b.is_ascii_digit());
     let number = number.parse().ok().filter(|n| digits && *n > 0)?;
```
- **Lesson**: Unsanitized user inputs representing numerical IDs must have trailing delimiters stripped before numeric parsing.

---

### Incident 4: Panic on Broken Pipe During Output Streaming (BUG-ST-04)
- **Context**: `src/events.rs` and terminal replay commands.
- **What Was Expected**: Running `sleepytoken replay docs/demo-night | head -n 3` prints the first three JSON/terminal events and terminates cleanly with exit code 0.
- **What Actually Happened**: The runtime crashed with `fatal runtime error: failed printing to stdout: Broken pipe` on the fourth emitted event, corrupting downstream pipelines and throwing non-zero exit codes.
- **Evidence in Repo**: Closed Issue #15 (`sleepytoken replay | head panics on a broken pipe`).
- **Root Cause**: Reliance on Rust's default `println!` macro, which panics when writing to an OS pipe whose read end has been closed by the downstream process (`head`).
- **Remediation Pattern**:
```rust
// Replace standard println! calls with a non-panicking wrapper:
fn safe_emit(msg: &str) {
    let stdout = std::io::stdout();
    let mut handle = stdout.lock();
    if let Err(err) = writeln!(handle, "{msg}") {
        if err.kind() == std::io::ErrorKind::BrokenPipe {
            std::process::exit(0);
        }
    }
}
```
- **Lesson**: Interactive CLI daemons emitting log streams must trap `ErrorKind::BrokenPipe` as a normal exit trigger.

---

### Incident 5: Subprocess Tree Leak on Windows Deadline Cancellation (BUG-ST-05)
- **Context**: `src/runner.rs`, process lifecycle manager on Windows.
- **What Was Expected**: When a night-time run hits a deadline or receives Ctrl-C, all spawned sub-agents (and any tools, compilers, or test runners those sub-agents spawned) must be terminated immediately.
- **What Actually Happened**: On POSIX, sub-processes were spawned with a new PGID and killed via `kill(-pgid, SIGTERM)`. On Windows, calling `child.kill()` only terminated the immediate shell or Node.js process wrapper. Any descendant processes (e.g., compile daemons, child Node processes, background test runners) remained running indefinitely, exhausting CPU and memory.
- **Evidence in Repo**: Closed Issue #13 (`Stop the agent's whole process tree on Windows`).
- **Root Cause**: Windows process lifecycles are independent of parent processes by default unless associated with an OS Job Object configured with termination-on-close limits.
- **Remediation Pattern**:
```rust
// Implementation via windows-sys Job Objects:
#[cfg(windows)]
pub fn assign_to_terminating_job(child_handle: windows_sys::Win32::Foundation::HANDLE) -> Result<()> {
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
        AssignProcessToJobObject(job, child_handle);
    }
    Ok(())
}
```
- **Lesson**: Process group cleanup on Windows requires Windows Job Objects with `JOB_OBJECT_LIMIT_KILL_ON_JOB_CLOSE`.

---

## 4. Microscopic Code-Level Invariants (Syntax, Infinite Loop, UI/UX & Concurrency Guards)

### 1. Micro-Syntax & Token-Level Precision

#### UTF-8 Byte Order Mark (BOM) Stripping Invariant
PowerShell 5.1's default `Set-Content -Encoding UTF8` and Windows text editors prepend a 3-byte UTF-8 Byte Order Mark (`0xEF, 0xBB, 0xBF` or Unicode `\u{feff}`) to text files. When deserializing TOML configurations (`src/config.rs`) or newline-delimited JSON events (`src/events.rs`), standard parsers fail immediately on byte 0.

```rust
// Invariant: Always strip leading BOM before passing text to TOML / JSON deserializers
pub fn sanitize_bom(text: &str) -> &str {
    text.strip_prefix('\u{feff}').unwrap_or(text)
}

// Byte-level variant for stream line readers:
pub fn sanitize_bom_bytes(raw: &[u8], line_index: usize) -> &[u8] {
    if line_index == 0 {
        raw.strip_prefix(b"\xef\xbb\xbf").unwrap_or(raw)
    } else {
        raw
    }
}
```

#### Tilde (`~`) Resolution Path Disambiguation
On Windows, `\` is a separator, while on Unix `\` is a valid filename character. `src/util.rs` enforces strict cross-platform boundary checks:

```rust
fn under_tilde(path: &str) -> Option<&str> {
    let rest = path.strip_prefix('~')?;
    // Only permit '\' on Windows; Unix must require literal '/'
    rest.strip_prefix('/')
        .or_else(|| rest.strip_prefix('\\').filter(|_| cfg!(windows)))
}
```

#### String Slice Length Integrity on Multi-Byte UTF-8
When slicing strings using length measurements (e.g., in `src/sources/trackers.rs`), byte offset math must match char boundaries:
```rust
// Safe: repo[..owner.len() + 1 + name.len()] is safe ONLY IF the delimiter is guaranteed single-byte ASCII ('/')
// If any variable contains multi-byte UTF-8, byte indices can slice within a scalar value, causing panics.
let (owner, name) = repo.split_once('/')?; // '/' is guaranteed 1-byte ASCII
let name = name.trim_end_matches(".git");
let repo = &repo[..owner.len() + 1 + name.len()]; // Guaranteed safe boundary
```

---

### 2. Infinite Loop & Recursion Guards

#### Cyclic Symlink Traversal Cap
In `src/init.rs`, `resolve_symlink_target` resolves recursive symbolic links without relying exclusively on `canonicalize`, guarding against cyclic symlink attacks:

```rust
fn resolve_symlink_target(path: &Path) -> Result<PathBuf> {
    if let Ok(real) = std::fs::canonicalize(path) {
        return Ok(real);
    }
    let mut cur = path.to_path_buf();
    // Invariant: Hard termination bound of 40 iterations (matching Linux MAXSYMLINKS)
    for _ in 0..40 {
        if !std::fs::symlink_metadata(&cur).is_ok_and(|m| m.file_type().is_symlink()) {
            return Ok(cur);
        }
        let to = std::fs::read_link(&cur)
            .with_context(|| format!("reading link {}", cur.display()))?;
        cur = if to.is_absolute() {
            to
        } else {
            cur.parent().unwrap_or_else(|| Path::new(".")).join(to)
        };
    }
    bail!("too many levels of symbolic links at {}", path.display())
}


## 3. Application to AI-Builder-Brain Project Construction
- **Applied Blueprints**: `astro-tailwind-v4`, `fullstack-ai-saas`, `universal-native-factory`
- **Regression Shield**: Prevents architectural drift across construction cycles.
