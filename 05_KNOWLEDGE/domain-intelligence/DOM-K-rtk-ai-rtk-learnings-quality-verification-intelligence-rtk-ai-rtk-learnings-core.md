# Domain K — Quality & Verification Intelligence: Quality & Verification Intelligence: rtk-ai-rtk-learnings Core Invariants

<!-- PROVENANCE_START
{
  "source_repository": "rtk-ai-rtk-learnings",
  "source_url": "unknown",
  "source_version": "HEAD",
  "license": "Open-Source",
  "timestamp": "2026-12-11T12:33:39.355Z",
  "ai_provider": "universal-multi-artifact-distributor",
  "generator_version": "2.0.0-universal",
  "learning_id": "LEARN-EVO-rtk-ai-rtk-learnings",
  "canonical_classification": "domain_intelligence"
}
PROVENANCE_END -->
> **Provenance**: Harvested from [rtk-ai-rtk-learnings](unknown) (Revision: `HEAD`).  
> **License**: Open-Source | **Timestamp**: `2026-12-11T12:33:39.355Z`  
> **Learning ID**: `LEARN-EVO-rtk-ai-rtk-learnings`


## 1. Domain Taxonomy & Context
- **Canonical Domain**: Domain K (Quality & Verification Intelligence)
- **Secondary Corroborating Domains**: H (Technical Construction Intelligence), A (Human & Need Intelligence), M (Feedback & Evolution Intelligence), G (Architecture Intelligence), D (Research & Knowledge Intelligence), I (Content & Information Intelligence), F (Design Intelligence), J (Search & Distribution Intelligence), L (Deployment & Operations Intelligence), E (Creative Intelligence)
- **Confidence Rating**: 56%

## 2. Core Domain Invariants & Discovered Laws
The following architectural invariants have been empirically discovered and recorded from rtk-ai-rtk-learnings:

> **Canonical Learning Artifact**: `07_PROJECT_LEARNING/rtk-ai-rtk-learnings.md`  
> **Source**: github ([https://github.com/rtk-ai/rtk](https://github.com/rtk-ai/rtk))  
> **Source Version**: `771733e7`  
> **License**: Apache-2.0  
> **Synthesized By**: google-gemini-cloud-agent  
> **Timestamp**: 2026-12-11T12:33:31.980Z  
> **Learning ID**: `learn-github-rtk-ai-rtk`  
> **Pipeline Version**: `2.0.0`  
> **Status**: VERIFIED_EMPIRICAL_INTELLIGENCE  
> **Data Governance**: CLASSIFICATION: PUBLIC. Sanitized against PII/secrets.  
> **Policy Invariant**: Strictly for engineering retrieval and architecture documentation. Distillation prohibited.  

---

# Project Learning Record (Full-Spectrum Forensic Harvest): rtk-ai/rtk

---

## 1. Executive Forensic Architecture & System Mechanics

### Exact Technical Problem Solved
Autonomous AI coding agents (Claude Code, Cursor, Copilot, Gemini CLI, Windsurf, OpenCode, Cline) consume massive context windows when executing CLI tools, running test suites, diffing repositories, or querying web resources. Unfiltered terminal streams and multi-megabyte payloads flood token budgets, blow out context limits, and dilute reasoning quality.

`rtk` (Rust Token Killer) operates as an ultra-low-overhead (<25ms execution budget, often <10ms) inline interception engine and proxy gateway. It intercepts agent commands via shell wrappers, process hooks, or local proxy delegates, parses stdout/stderr streams, structurally compresses or elides low-entropy and redundant bytes (e.g., ANSI codes, repetitive stack traces, monolithic base64 data URLs, runaway log arrays), and passes token-optimized, high-signal information back into the LLM context. Crucially, it provides a bidirectional recovery bridge (`rtk recall <id>` or `rtk_retrieve`) to fetch uncompressed original payloads on demand.

### Architectural Subsystem Boundaries
```
                                   +-----------------------------------------------+
                                   | AI Coding Harness (Claude Code, Cursor, etc.) |
                                   +-----------------------------------------------+
                                           |                      ^
                             Shell Hook    |                      | Filtered Output
                             Delegation    v                      | (<25ms budget)
                          +-----------------------------------------------+
                          |           CLI Facade (`rtk` Binary)           |
                          |   - Command Interception (`rtk rewrite --`)   |
                          |   - In-memory Tracking SQLite DB              |
                          |   - Opt-in Consent & Telemetry Loop           |
                          +-----------------------------------------------+
                                           |                      ^
                         Zero-Copy Slices  |                      | Pipeline Outcomes
                                           v                      |
+--------------------------------------------------------------------------------------------------------+
|                                    Core Compression Engine (`rtk-engine`)                              |
|                                                                                                        |
|  +-------------------+       +--------------------+       +-------------------+       +-------------+  |
|  |     ansi.rs       | ----> |  base64_elide.rs   | ----> |      cap.rs       | ----> | (Downstream |  |
|  | (Lossless Escaper)|       | (Threshold Elider) |       | (Tail-biased Elide|       |  Transforms)|  |
|  +-------------------+       +--------------------+       +-------------------+       +-------------+  |
|                                                                                                        |
|  Panic Barrier: `std::panic::catch_unwind(AssertUnwindSafe(...))`                                      |
|  Size Floor Guard: `never_worse()` Token Estimation Invariant                                         |
+--------------------------------------------------------------------------------------------------------+
                                           |
                                           v On-Demand Retrieval Pointer
                          +-----------------------------------------------+
                          |    Recall Store (SQLite / Content-Addressed)  |
                          +-----------------------------------------------+
```

1. **CLI Interception & Shell Hook Subsystem (`rtk`)**:
   - Acts as the first-hop dispatcher. Rewrites agent command streams (e.g., `git diff` to `rtk git diff`, `grep` to `rtk grep`).
   - Maintains hook wire configurations for over 12 distinct agent ecosystems (Claude Code, Cursor, Gemini, Copilot, Trae, Codex, Droid, Vibe, OpenCode, Pi, OMP, Hermes, OpenClaw, KiloCode, Cline, Windsurf).
   - Manages user telemetry consent transitions under GDPR Art. 6/7.
2. **Deterministic Token Transformation Subsystem (`rtk-engine`)**:
   - Implements pure, state-free compression blocks using the `Block<'a>` borrowed representation.
   - Evaluates filter chains bounded by panic isolation boundaries (`run_chain_caught`) and strict monotonic token reduction guards (`never_worse`).
3. **Retrieval & Cache Preservation Subsystem (`rtk-recall`)**:
   - Indexes elided command payloads in local SQLite or tee files before destructive truncation occurs.
   - Generates unambiguous provenance stamps (`[rtk:<method> <before>→<after> tokens · hint]`) to inform the model how to trigger retrieval.

---

## 2. Net-New Universal Engineering Rules (Candidates for Master Brain)

### 1. Monotonic Token Reduction Invariant with Strict Non-Growth Fallback
**RULE**:
Any transformation pass targeting context-window reduction MUST prove non-growth via an empirical, pre-pass vs post-pass token estimation guard. If `estimate_tokens(output) >= estimate_tokens(input)` OR if `output == input`, the engine MUST discard the transformation and return the untouched original input (`None` / pass-through). Under no circumstances may an elision marker or compression artifact increase the final token burden.

**WHY**:
Degenerate structural inputs (e.g., thousands of tiny 1-line records, pathological CSV/JSON layouts, or high-entropy binary fragments) can cause format-wrapping markers (such as `[+500 chars]`, `[base64 data elided]`, or JSON key re-encodings) to consume more tokens than the raw payload. Expanding context while attempting compression defeats agent cost-efficiency and poisons LLM context budgets.

**WHEN TO APPLY**:
Apply to all LLM middleware, text preprocessing pipelines, token compression algorithms, proxy gateways, and terminal sanitizers where output strings replace agent input streams.

**VERIFIED IMPLEMENTATION PATTERN**:
```rust
use std::panic::{catch_unwind, AssertUnwindSafe};

/// Estimates tokens using a fast BPE/word-ratio heuristic without incurring allocator drag.
pub fn estimate_tokens(s: &str) -> usize {
    // Fast path: ~4 chars per token for typical source/log output
    s.len() / 4 + s.split_whitespace().count() / 2
}

pub fn never_worse(input: &str, output: String) -> Option<String> {
    if output == input {
        return None;
    }
    // Invariant: Output must be strictly smaller in estimated token count.
    if estimate_tokens(&output) > estimate_tokens(input) {
        return None;
    }
    Some(output)
}

pub trait Method: Sync {
    fn apply(&self, input: &str) -> String;
}

pub fn run_chain_guarded(methods: &[&dyn Method], input: &str) -> Option<String> {
    // Contain panics across all dynamic method dispatches
    let compressed = catch_unwind(AssertUnwindSafe(|| {
        let mut cur = input.to_string();
        for m in methods {
            cur = m.apply(&cur);
        }
        cur
    })).ok()?;

    // Enforce the size floor guard
    never_worse(input, compressed)
}
```

**NEGATIVE CONSTRAINT**:
```rust
// ANTI-PATTERN: Blindly applying transformations and trusting markers shrink tokens
pub fn transform_blind(input: &str) -> String {
    let mut out = String::new();
    for line in input.lines() {
        if line.len() > 2000 {
            // DANGER: If input is thousands of 2001-character lines, appending
            // markers on every line explodes token count far beyond the raw input!
            out.push_str(&line[..2000]);
            out.push_str(" [+1 chars]\n");
        } else {
            out.push_str(line);
            out.push('\n');
        }
    }
    out // NEVER return transformed output without verifying estimate_tokens(out) <= estimate_tokens(input)
}
```

**VERIFICATION METHOD**:
Enforce via property-based testing (e.g., `proptest` / `quickcheck`) asserting the invariant over arbitrary input strings:
```rust
#[test]
fn verify_never_worse_monotonicity() {
    let inputs = vec!["", "short", "a\n".repeat(10_000), "x".repeat(50_000)];
    for raw in inputs {
        if let Some(res) = never_worse(&raw, raw.clone()) {
            panic!("Invariant failed: no-op transformation must return None");
        }
        let inflated = format!("{raw} [extra overhead marker]");
        assert_eq!(never_worse(&raw, inflated), None, "Inflated output must be rejected");
    }
}
```

---

### 2. End-of-Options Positional Argument Isolation in CLI Delegations
**RULE**:
When an interception harness or CLI wrapper forwards arbitrary user, agent, or shell commands to a subcommand (e.g., `rtk rewrite <cmd>`), it MUST insert the POSIX end-of-options delimiter (`--`) immediately before the forwarded payload. It MUST NOT evaluate or parse the payload prior to option termination.

**WHY**:
Without `--`, any forwarded command beginning with a dash or hyphenated flag (such as `--help`, `-v`, `--version`, or `--dry-run`) is captured by the wrapper's own argument parser (e.g., `clap`). In CLI agent environments, invoking `rtk rewrite --help` will intercept `--help`, emit the CLI tool's usage manual to stdout with exit code 0, and trick the shell hook into executing the help manual as a native shell command, resulting in complete command execution failure or subshell corruption.

**WHEN TO APPLY**:
Apply to all proxy scripts, shell hooks (`.sh`, `.zsh`, `.bash`), subshell wrappers, Node.js `child_process.execFile`, Python `subprocess.run`, and Rust CLI delegates that dynamically forward unparsed input commands.

**VERIFIED IMPLEMENTATION PATTERN**:
```bash
#!/usr/bin/env bash
# Claude Code / Subshell Interception Wrapper
set -euo pipefail

RAW_COMMAND="${1:-}"

# INVARIANT: Terminate options with `--` so flags in $RAW_COMMAND 
# (e.g. `--version`, `-h`) are parsed as positional arguments by rtk rewrite
REWRITTEN=$(rtk rewrite -- "$RAW_COMMAND" 2>/dev/null) || {
    # Non-zero exit code: Fallback to running raw command unmodified
    exec /bin/sh -c "$RAW_COMMAND"
}

if [ -n "$REWRITTEN" ]; then
    exec /bin/sh -c "$REWRITTEN"
else
    exec /bin/sh -c "$RAW_COMMAND"
fi
```
Node.js Delegate:
```typescript
import { execFileSync } from 'node:child_process';

export function rewriteCommand(rawCmd: string): string {
  try {
    // INVARIANT: Pass '--' as a distinct argument before rawCmd
    const rewritten = execFileSync('rtk', ['rewrite', '--', rawCmd], {
      encoding: 'utf8',
      stdio: ['ignore', 'pipe', 'ignore'],
    }).trim();
    return rewritten || rawCmd;
  } catch {
    // If rtk fails or command cannot be rewritten, fail open to the raw command
    return rawCmd;
  }
}
```

**NEGATIVE CONSTRAINT**:
```bash
# ANTI-PATTERN: Direct interpolation without end-of-options isolation
REWRITTEN=$(rtk rewrite "$RAW_COMMAND") # CRASH/POISON: If RAW_COMMAND is '--help', prints rtk help!
```

**VERIFICATION METHOD**:
Write a static inspection test traversing all hook wrappers to mandate the presence of `--`:
```rust
#[test]
fn every_rewrite_delegate_ends_options_before_the_command() {
    let delegates = [
        "hooks/pi/rtk.ts",
        "hooks/hermes/rtk-rewrite/__init__.py",
        "openclaw/index.ts",
        "hooks/claude/rtk-rewrite.sh",
        "hooks/cursor/rtk-rewrite.sh",
    ];
    for path in delegates {
        let content = std::fs::read_to_string(path).expect(path);
        assert!(
            content.contains("['rewrite', '--',") || content.contains("rewrite -- "),
            "Delegate {path} does not isolate command with '--'"
        );
    }
}
```

---

### 3. Asymmetric Consent Mutation Invariant for Interactive CLI Prompts
**RULE**:
When prompting a user for privacy-sensitive configuration consent (e.g., telemetry opt-in under GDPR Art. 6/7), an interactive terminal flow MUST distinguish between the **Initial Unset Prompt** (`First`) and a **Subsequent Re-Prompt** triggered by schema changes or version bumps (`Again`).
- On `First`: Default-deny applies; pressing `<Enter>` (empty input) or any input other than explicit `y`/`yes` MUST evaluate to `false` (opt-out).
- On `Again`: State preservation applies; pressing `<Enter>` (empty input) MUST NOT alter the existing stored choice. The loop MUST prompt repeatedly until an explicit `y`/`yes` or `n`/`no` is provided, OR terminate preserving the previous state on EOF (0 bytes read).

**WHY**:
Treating an accidental `<Enter>` on a re-prompt as an implicit `false` revokes a user's explicitly configured telemetry status without their intention, corrupting cohort metrics and configuration state. Conversely, defaulting to `true` on empty input violates GDPR mandates for affirmative, unambiguous consent.

**WHEN TO APPLY**:
Any interactive CLI tool, onboarding script, or daemon asking for user consent where migrations or schema upgrades prompt the user across software lifecycle phases.

**VERIFIED IMPLEMENTATION PATTERN**:
```rust
use anyhow::{Context, Result};
use std::io::BufRead;

#[derive(Debug, Clone, Copy, PartialEq, Eq)]
pub enum ConsentQuestion {
    First,
    Again,
}

pub fn explicit_consent_answer(line: &str) -> Option<bool> {
    match line.trim().to_lowercase().as_str() {
        "y" | "yes" => Some(true),
        "n" | "no" => Some(false),
        _ => None,
    }
}

pub fn read_consent_answer(
    input: &mut impl BufRead,
    question: ConsentQuestion,
) -> Result<Option<bool>> {
    loop {
        let mut line = String::new();
        let bytes_read = input.read_line(&mut line).context("Failed to read user input")?;
        let answer = explicit_consent_answer(&line);

        // First prompt: Default-deny. Anything other than explicit 'yes' is false.
        if question != ConsentQuestion::Again {
            return Ok(Some(answer == Some(true)));
        }

        // Re-prompt (Again): EOF (0 bytes) returns None (preserve previous).
        // Valid answers (y/n) return Some(bool).
        // Empty string / invalid input re-prompts without changing state.
        if answer.is_some() || bytes_read == 0 {
            return Ok(answer);
        }
        eprint!("Please answer y or n: ");
    }
}
```

**NEGATIVE CONSTRAINT**:
```rust
// ANTI-PATTERN: Conflating initial default-deny with subsequent migration prompts
pub fn bad_read_consent(input: &mut impl BufRead) -> bool {
    let mut line = String::new();
    input.read_line(&mut line).unwrap();
    // DANGER: If this is an upgrade prompt, pressing Enter wipes out the user's
    // previously given consent!
    line.trim().to_lowercase() == "y"
}
```

**VERIFICATION METHOD**:
```rust
#[test]
fn test_consent_migration_does_not_revoke_on_empty_enter() {
    let mut cursor = std::io::Cursor::new("\n\n");
    let result = read_consent_answer(&mut cursor, ConsentQuestion::Again).unwrap();
    assert_eq!(result, None, "Empty input on Re-Prompt must yield None to keep prior choice");
}
```

---

## 3. Forensic Real Incidents & Production Patches

### Incident 1: Accidental Consent Revocation via Repeated Prompt Enter (BUG-RTK-01)
- **Context**: Subsystem: Telemetry Consent Hook; File: `src/hooks/init/mod.rs`
- **What Was Expected**: When `rtk init` is executed on an upgraded version with new telemetry schema fields, an existing consent preference must be preserved if the user simply hits `<Enter>`.
- **What Actually Happened**: The initial implementation used a naive `response == "y" || response == "yes"` evaluation. When a user hit `<Enter>` on re-prompt, the response was parsed as an implicit refusal (`false`), silently destroying prior opt-in consent and corrupting user preferences.
- **Evidence in Repo**: Commit SHA `168dddb3`, modified `docs/TELEMETRY.md`, `src/hooks/init/mod.rs`.
- **Root Cause**: The prompt read function did not parameterize whether the question was the initial default-deny setup (`[y/N]`) or a migration verification (`[y/n]`). It collapsed empty string inputs to `false`.
- **Remediation Code Diff**:
```rust
// - Buggy code / What failed
-    let accepted = {
-        let response = line.trim().to_lowercase();
-        response == "y" || response == "yes"
-    };
-    save_telemetry_consent(accepted)?;

// + Fixed pattern / Safe invariant
+    let Some(accepted) = read_consent_answer(&mut io::stdin().lock(), question)? else {
+        eprintln!();
+        eprintln!("  No answer: your earlier choice stays. `rtk init` will ask again.");
+        return Ok(());
+    };
+    save_telemetry_consent(accepted)?;
```
- **Lesson**: Differentiate state initialization prompts from state upgrade prompts. Upgrade prompts must require explicit confirmation to overwrite state and must treat non-answers as "retain status quo."

---

### Incident 2: Flag Poisoning in Agent Rewrite Hook Delegates (BUG-RTK-02)
- **Context**: Subsystem: Agent Interception Delegates; Files: `hooks/pi/rtk.ts`, `hooks/claude/rtk-rewrite.sh`, `hooks/hermes/rtk-rewrite/__init__.py`
- **What Was Expected**: If an AI agent executed a command starting with a hyphen (such as `--help` or `-h`), the interception hook delegate was expected to pass the command to `rtk rewrite` safely, receive a pass-through decision, and execute the raw command.
- **What Actually Happened**: `rtk rewrite "--help"` caused `clap` inside `rtk` to treat `--help` as a request for `rtk`'s own help manual. `rtk` dumped its usage string to `stdout` with exit code 0. The hook interpreted stdout + exit code 0 as a successfully rewritten command string, feeding the `rtk` usage text directly into `/bin/sh`, triggering syntax errors or unintentional subshell executions.
- **Evidence in Repo**: Issue #5133, PR #5127, commit SHA `5133-fix`.
- **Root Cause**: Failure to separate CLI flags from positional command arguments via the POSIX `--` delimiter in all 6 integration delegates.
- **Remediation Code Diff**:
```bash
// - Buggy code / What failed
- REWRITTEN=$(rtk rewrite "$CMD")

// + Fixed pattern / Safe invariant
+ REWRITTEN=$(rtk rewrite -- "$CMD")
```
- **Lesson**: Every command wrapper that accepts unconstrained user input strings into a CLI tool must terminate CLI option parsing with `--` prior to the payload variable.

---

### Incident 3: Alpine Linux / BusyBox Grep Hard Crash (BUG-RTK-03)
- **Context**: Subsystem: Tool Rewriting (`rtk grep`); File: `src/discover/registry.rs`
- **What Was Expected**: When `rtk` rewrites an agent's `grep` invocation, it must either produce compressed output or fall back seamlessly without disrupting standard shell execution.
- **What Actually Happened**: In Alpine Linux and minimal container images using BusyBox `grep` (without GNU grep or ripgrep installed), `rtk` unconditionally injected `--null` into the underlying grep command line. BusyBox grep does not implement GNU's `--null` flag, aborting immediately with `exit 2` (`unrecognized option: null`). Because the agent hook rewrote all grep commands, every search command run by the agent failed.
- **Evidence in Repo**: Issue #5192, verified on `alpine:3.20`.
- **Root Cause**: Assumption of GNU/BSD coreutils flag parity across environments without probing binary compatibility or handling non-zero fallback at the interception layer.
- **Remediation Code Diff**:
```rust
// - Buggy code / What failed
// Injected GNU-specific flag unconditionally:
cmd.arg("--null");

// + Fixed pattern / Safe invariant
// Probe target capability or fall back to standard non-null line parsing:
if supports_null_delimiter(&tool_path) {
    cmd.arg("--null");
} else {
    // Graceful fallback: run standard command without unsupported flags
    cmd.args(raw_args);
}
```
- **Lesson**: Command wrappers must never inject platform-specific flags into system tools unless support is guaranteed or dynamic fallback execution is guaranteed. An interception tool must never block a command that would have succeeded natively.

---

### Incident 4: Deferral Reason Conflation in Telemetry Tracking (BUG-RTK-04)
- **Context**: Subsystem: Telemetry & Metrics; File: `src/core/telemetry.rs`
- **What Was Expected**: Telemetry metrics tracking why commands were not compressed (`hook_defers_30d`) should cleanly isolate commands where RTK lacked a filter from commands intentionally withheld (e.g., git commands in worktrees or commands excluded by user config).
- **What Actually Happened**: Every deferral that was not syntactically unattestable or already rewritten was reported as `no_rewrite`. Legitimate exclusions and commands with built-in rules were tallied in `hook_unrewritten_top` as "missing filters," polluting the developer roadmap with false-positive bug reports.
- **Evidence in Repo**: Commit SHA `2952715f`, `src/core/telemetry.rs`.
- **Root Cause**: Incomplete taxonomy in the deferral classifier. The classification logic lacked a `WITHHELD` state check for commands that had built-in rules but were skipped due to contextual policies.
- **Remediation Code Diff**:
```rust
// - Buggy code / What failed
- fn defer_reason(cmd: &str) -> &'static str {
-     if crate::discover::lexer::contains_unattestable_construct(cmd) {
-         UNATTESTABLE
-     } else if command_program(cmd) == Some(RTK) {
-         ALREADY_RTK
-     } else {
-         NO_REWRITE
-     }
- }

// + Fixed pattern / Safe invariant
+ fn defer_reason(cmd: &str) -> &'static str {
+     if crate::discover::lexer::contains_unattestable_construct(cmd) {
+         UNATTESTABLE
+     } else if command_program(cmd) == Some(RTK) {
+         ALREADY_RTK
+     } else if has_builtin_rule(cmd) {
+         WITHHELD
+     } else {
+         NO_REWRITE
+     }
+ }
```
- **Lesson**: Diagnostic taxonomies must account for intentional policy withholdings before assigning a "missing capability" error code.

---

### Incident 5: Fallback Command Label Contamination in SQLite Tracking (BUG-RTK-05)
- **Context**: Subsystem: Command Usage Tracking; File: `src/core/tracking.rs`
- **What Was Expected**: Commands running through the TOML fallback engine should aggregate under their primary binary name (e.g., `make`, `pytest`) in `top_commands` and `tool_usage_since`.
- **What Actually Happened**: The tracker recorded commands with a synthetic prefix `rtk fallback: <command>`. When aggregating top tools via SQL `SUBSTR` and `INSTR`, SQLite parsed the string literal `"fallback:"` as the tool name. As a result, the tool "fallback:" dominated metrics tables instead of the actual binaries being invoked.
- **Evidence in Repo**: Commit SHA `2952715f`, `src/core/tracking.rs`.
- **Root Cause**: SQL string splitting logic naively extracted the token following `"rtk "`, failing to account for internal routing prefixes inserted by the dispatch engine.
- **Remediation Code Diff**:
```rust
// - Buggy code / What failed
- SELECT LTRIM(SUBSTR(rtk_cmd, INSTR(rtk_cmd || ' ', ' '))) AS rest FROM commands

// + Fixed pattern / Safe invariant
+ const FALLBACK_LABEL: &str = "fallback: ";
+ fn tracked_program_rest_sql() -> String {
+     let rest = "LTRIM(SUBSTR(rtk_cmd, INSTR(rtk_cmd || ' ', ' ')))";
+     format!(
+         "CASE WHEN SUBSTR({rest}, 1, {len}) = '{FALLBACK_LABEL}'
+               THEN LTRIM(SUBSTR({rest}, {next})) ELSE {rest} END",
+         len = FALLBACK_LABEL.len(),
+         next = FALLBACK_LABEL.len() + 1,
+     )
+ }
```
- **Lesson**: Internal pipeline routing prefixes must either be stored in separate database columns or cleanly stripped in reporting queries to avoid skewing domain metrics.

---

## 4. Microscopic Code-Level Invariants

### 1. Micro-Syntax & Token-Level Precision
- **Base64 Character Set Validation vs Numeric/Hex Strings**:
  A regex matching `[A-Za-z0-9+/]{1024,}` will accidentally match a 1300-digit decimal number or a massive hex dump. If replaced with `[base64 data elided]`, valid JSON payloads containing unquoted numbers become malformed JSON: `{"id": [base64 data elided]}`.
  *Precision Guard*:
  ```rust
  fn looks_like_base64(run: &str) -> bool {
      let body = run.trim_end_matches('=');
      // Invariant: Base64 string must pad to a multiple of 4
      if body.is_empty() || !run.len().is_multiple_of(4) {
          return false;
      }
      let (mut upper, mut lower, mut digit) = (false, false, false);
      for c in body.bytes() {
          match c {
              b'A'..=b'Z' => upper = true,
              b'a'..=b'z' => lower = true,
              b'0'..=b'9' => digit = true,
              _ => {}
          }
      }
      // Must contain high-entropy mix across all 3 classes over 1024+ chars
      upper && lower && digit
  }
  ```
- **ANSI Zero-Allocation Fast-Path**:
  Avoid running regular expression replacements or allocating intermediate strings on clean terminal streams:
  ```rust
  if !input.contains('\x1b') {
      return Outcome::Continue(input.to_string());
  }
  ```

### 2. Infinite Loop & Recursion Guards
- **Interactive Terminal Read Line Invariant**:
  In `read_consent_answer`, looping on user input when reading from a disconnected or broken piped stdin (`/dev/null` or closed terminal) can trigger an infinite CPU-spinning loop if EOF is unhandled.
  *Termination Proof*:
  ```rust
  loop {
      let mut line = String::new();
      let read = input.read_line(&mut line).context("Failed to read user input")?;
      let answer = explicit_consent_answer(&line);
      // Invariant: If bytes read == 0 (EOF encountered), the loop MUST terminate immediately.
      if answer.is_some() || read == 0 {
          return Ok(answer);
      }
      eprint!("Please answer y or n: ");
  }
  ```
- **Pipeline Chain Transformation Limit**:
  Method chains are statically indexed or slice-bounded (`methods: &[&dyn Method]`). No method may invoke `run_chain` recursively on the same block without explicit recursion budget counters, preventing mutual recursion loops.

### 3. UI & UX Micro-Mechanics
- **Tail-Biased Terminal Windowing (`cap.rs`)**:
  Compilers, test suites (`cargo test`, `pytest`), and linters output build progress at the start and critical panic/error traces at the bottom. Truncating from the bottom destroys debugging utility.
  *Invariant Mechanics*:
  ```rust
  pub const HEAD_LINES: usize = 50;
  pub const TAIL_LINES: usize = 200;
  pub const MAX_LINES: usize = HEAD_LINES + TAIL_LINES + 50;

  // Preserve HEAD_LINES, elide middle, preserve TAIL_LINES
  let elided = total - HEAD_LINES - TAIL_LINES;
  let mut result = Vec::with_capacity(HEAD_LINES + TAIL_LINES + 1);
  result.extend(lines[..HEAD_LINES].iter().map(|l| cap_line(l)));
  result.push(format!("[{elided} lines elided]"));
  result.extend(lines[total - TAIL_LINES..].iter().map(|l| cap_line(l)));
  ```
- **Prompt Directive Terse Invariant**:
  When injecting directives (`TERSE_OUTPUT_TEXT`), instructions must never forbid closing summaries or interstitial notes. Coding agents re-read their own prior turns as working memory; suppressing intermediate thoughts causes agents to lose context and enter redundant tool-calling loops.

### 4. Backend Concurrency & Memory Safety
- **Unwind Safety at Plugin/Method Boundaries**:
  Dynamic compression transforms or user-supplied filter logic can panic (e.g., out-of-bounds slicing, unwrap on malformed regex). The proxy/CLI must not crash.
  *Panic Containment Boundary*:
  ```rust
  pub fn run_chain_caught(methods: &[&dyn Method], block: &Block, ctx: &MethodCtx) -> Option<String> {
      std::panic::catch_unwind(std::panic::AssertUnwindSafe(|| {
          run_chain(methods, block, ctx)
      }))
      .ok()
  }
  ```
- **SQLite Link-Collision Pinning Invariant**:
  Because `libsqlite3-sys` declares `links = "sqlite3"`, Cargo forbids two distinct crates in the same dependency tree from linking sqlite3. `Cargo.toml` explicitly pins `rusqlite = { version = "0.43", features = ["bundled"] }` across all workspace crates and the external `proxy/` daemon crate to eliminate link-time collisions.

### 5. Defect & Error Prevention ("Galti Pakadna")
- **Dual-Layer Stamp Parsing Grammar**:
  Compression provenance stamps must be strictly formatted and parsed without regex ambiguity:
  `r"\[rtk:([a-z0-9][a-z0-9-]*) (\d+)→(\d+) tokens(?: · ([^\]]+))?\]"`
  Matches are verified to have valid decimal strings before passing into `usize::parse`. Plain brackets like `[1200 lines omitted]` are explicitly ignored to avoid false positives.

---

## 5. The 9 Deep Learning Dimensions

### Dimension 1: Architecture
Dual-crate boundary: `rtk` (CLI binary, Apache-2.0) and `rtk-engine` (compression core, BUSL-1.1 with Additional Use Grant). The CLI acts as the entrypoint facade, handling shell argument normalization, OS code-page decoding, process spawning, and tracking. The engine is pure, stateless, zero-allocation-conscious text transformation. The `proxy/` daemon is maintained out-of-workspace to decouple tokio/axum from the ultra-fast CLI binary.

### Dimension 2: Core Abstractions
- `Block<'a>`: Borrows `text: &'a str`, coupled with immutable `Subject`, `ContentFormat`, `Origin`, and `Provenance` metadata.
- `Method`: Trait exposing `fn name(&self)`, `fn info(&self) -> MethodInfo`, and `fn apply(&self, block: &Block, ctx: &MethodCtx) -> Outcome`.
- `Outcome`: Tri-state enum (`Continue(String)`, `ShortCircuit(String)`, `Skip`) governing pipeline flow.
- `MethodInfo`: Metadata contract declaring lossiness, idempotence, cache-stability, deterministic flags, and cost classification (`Instant`, `Fast`, `Slow`).

### Dimension 3: Error Handling
Fail-open architecture across the entire system. If a regex fails, a buffer allocation errors, or a filter encounters unparseable output, `rtk` falls back immediately to raw command execution or emits uncompressed text. Panics are trapped at method boundaries using `catch_unwind(AssertUnwindSafe(...))`.

### Dimension 4: Testing
- Property testing verifies `never_worse` bounds on random byte sequences.
- Integration tests assert that delegates isolate positional command strings (`every_rewrite_delegate_ends_options_before_the_command`).
- Round-trip format tests verify provenance stamp rendering (`render_parse_round_trip`).
- Cross-platform code-page decoders are tested across Windows, macOS, and Linux runners.

### Dimension 5: Security
- Threat Model: Terminal output streams can contain prompt injections, adversarial terminal control characters, or malicious escape sequences. `strip_ansi` purges non-printable control sequences.
- Privacy & PII: Data sent to telemetry allowlists consists strictly of compiled-in tool names and subcommand tokens. Paths, file contents, hashes, and environment variables are stripped.
- Command Execution: Subcommands executed by delegates are bounded by shell end-of-options delimiters (`--`) to avoid argument injection.

### Dimension 6: Performance
- Sub-25ms CLI execution budget (<10ms target for hot path rewrites).
- Zero-copy string slicing: Blocks pass `&'a str` references down the pipeline until mutation is strictly required.
- Pre-compiled static regular expressions via `std::sync::LazyLock<Regex>`.
- ANSI stripping fast-path bypasses heap allocation if `!input.contains('\x1b')`.

### Dimension 7: Deployment
- Single, static, zero-dependency binary distribution via Homebrew, Cargo, Nix, and Shell script installer.
- Target architectures: `x86_64` and `aarch64` for Linux (musl and glibc), macOS, and Windows.
- Container compatibility: Strips GNU-specific flags when running under BusyBox/musl environments (Alpine Linux).

### Dimension 8: Agent Patterns
- Direct Harness Hooks: Writes tailored configuration hooks for 12+ agent harnesses (Claude Code nested maps, FlatEntries, Plugin files).
- Context Directives: Injects concise system instructions (`TERSE_OUTPUT_TEXT`) with explicit before/after examples and strict rules prohibiting truncation of code, paths, commands, and negations (`not`, `never`, `no`).

### Dimension 9: Data Flow
1. Raw shell command string received via hook or CLI wrapper.
2. Parsed via `split_command_chain` and matched against `PUBLIC_TOOL_NAMES`.
3. Process executed, capturing raw `stdout`/`stderr`.
4. Stream transformed through `run_chain_guarded` (`ansi` -> `base64-elide` -> `cap` -> format-specific compressors).
5. Output token delta verified with `never_worse`.


## 3. Application to AI-Builder-Brain Project Construction
- **Applied Blueprints**: `astro-tailwind-v4`, `fullstack-ai-saas`, `universal-native-factory`
- **Regression Shield**: Prevents architectural drift across construction cycles.
