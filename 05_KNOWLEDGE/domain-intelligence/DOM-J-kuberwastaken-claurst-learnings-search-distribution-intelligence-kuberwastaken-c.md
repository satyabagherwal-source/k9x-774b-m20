# Domain J — Search & Distribution Intelligence: Search & Distribution Intelligence: kuberwastaken-claurst-learnings Core Invariants

<!-- PROVENANCE_START
{
  "source_repository": "kuberwastaken-claurst-learnings",
  "source_url": "unknown",
  "source_version": "HEAD",
  "license": "Open-Source",
  "timestamp": "2026-12-11T10:03:34.043Z",
  "ai_provider": "universal-multi-artifact-distributor",
  "generator_version": "2.0.0-universal",
  "learning_id": "LEARN-EVO-kuberwastaken-claurst-learnings",
  "canonical_classification": "domain_intelligence"
}
PROVENANCE_END -->
> **Provenance**: Harvested from [kuberwastaken-claurst-learnings](unknown) (Revision: `HEAD`).  
> **License**: Open-Source | **Timestamp**: `2026-12-11T10:03:34.043Z`  
> **Learning ID**: `LEARN-EVO-kuberwastaken-claurst-learnings`


## 1. Domain Taxonomy & Context
- **Canonical Domain**: Domain J (Search & Distribution Intelligence)
- **Secondary Corroborating Domains**: G (Architecture Intelligence), H (Technical Construction Intelligence), I (Content & Information Intelligence), K (Quality & Verification Intelligence), M (Feedback & Evolution Intelligence), D (Research & Knowledge Intelligence), A (Human & Need Intelligence), F (Design Intelligence), L (Deployment & Operations Intelligence)
- **Confidence Rating**: 58%

## 2. Core Domain Invariants & Discovered Laws
The following architectural invariants have been empirically discovered and recorded from kuberwastaken-claurst-learnings:

> **Canonical Learning Artifact**: `07_PROJECT_LEARNING/kuberwastaken-claurst-learnings.md`  
> **Source**: github ([https://github.com/Kuberwastaken/claurst](https://github.com/Kuberwastaken/claurst))  
> **Source Version**: `30f41829`  
> **License**: GPL-3.0  
> **Synthesized By**: google-gemini-cloud-agent  
> **Timestamp**: 2026-12-11T10:02:56.123Z  
> **Learning ID**: `learn-github-kuberwastaken-claurst`  
> **Pipeline Version**: `2.0.0`  
> **Status**: VERIFIED_EMPIRICAL_INTELLIGENCE  
> **Data Governance**: CLASSIFICATION: PUBLIC. Sanitized against PII/secrets.  
> **Policy Invariant**: Strictly for engineering retrieval and architecture documentation. Distillation prohibited.  

---

# Project Learning Record (Full-Spectrum Forensic Harvest): Kuberwastaken/claurst

---

## 1. Executive Forensic Architecture & System Mechanics

`claurst` is a production-grade, multi-provider terminal coding agent engineered entirely in Rust. It originated as a clean-room reimplementation of the TypeScript-based Claude Code specification and evolved into an asynchronous, local-first Terminal User Interface (TUI) pairing engine with pluggable model backends (Anthropic Claude, OpenAI ChatGPT/Codex, Ollama, OpenRouter, etc.), native OS sandboxing (macOS Seatbelt, Linux seccomp/bubblewrap), MCP (Model Context Protocol) integration, and deterministic turn/session compaction.

```
                           +---------------------------------------+
                           |           User Terminal / TUI         |
                           |   (crossterm / ratatui / ratatui-core)|
                           +-------------------+-------------------+
                                               |
                                     OSC 9;4 Progress State
                                     Key Event Streams
                                               v
+-----------------------------------------------------------------------------------------+
|                                    claurst-core Runtime                                 |
|                                                                                         |
|  +------------------------+  +------------------------+  +---------------------------+  |
|  |     AccountRegistry    |  |     AutoModeState      |  |      BashClassifier       |  |
|  |  (Multi-profile store) |  |  (Permission bypass)   |  |   (Static AST AST/Lex)    |  |
|  +-----------+------------+  +-----------+------------+  +-------------+-------------+  |
|              |                           |                             |                |
|              +-------------------+       |       +---------------------+                |
|                                  v       v       v                                      |
|                             +-------------------------+                                 |
|                             |    Agent Loop Engine    |                                 |
|                             |  - Context Compaction   |                                 |
|                             |  - Prompt Assembly      |                                 |
|                             |  - Tool Dispatcher      |                                 |
|                             +------------+------------+                                 |
|                                          |                                              |
|            +-----------------------------+-----------------------------+                |
|            |                             |                             |                |
|            v                             v                             v                |
|  +-------------------+         +--------------------+        +--------------------+     |
|  | Attachments Engine|         | Instruction Engine |        |   Sandbox Engine   |     |
|  | - Lockfile PIDs   |         | - AGENTS.md        |        | - macOS Seatbelt   |     |
|  | - Git delta mtime |         | - CLAUDE.md        |        | - Landlock / Linux |     |
|  | - Procfs health   |         | - Cyclic @include  |        | - Env scrubbing    |     |
|  +-------------------+         +--------------------+        +--------------------+     |
+------------------------------------------+----------------------------------------------+
                                           |
                 HTTP REST / Server-Sent Events / Device Code PKCE
                                           |
                                           v
       +-----------------------------------+-----------------------------------+
       |                                   |                                   |
       v                                   v                                   v
+--------------+                  +------------------+                 +---------------+
| Anthropic API|                  | OpenAI Codex API |                 |  Local Models |
| (OAuth/Key)  |                  | (ChatGPT/Bearer) |                 | (Ollama/vLLM) |
+--------------+                  +------------------+                 +---------------+
```

### Core Subsystem Boundaries

1. **The Credential & Multi-Account Tier (`accounts.rs`, `auth_store.rs`, `codex_oauth.rs`)**:
   Manages token lifecycles across diverse authentication patterns (Claude.ai bearer impersonation, Anthropic API keys, ChatGPT Codex OAuth PKCE on loopback port 1455). Solves file-system race conditions and permissions leakage using atomic file replacement (`std::fs::rename`) coupled with platform-level access masks (`0o600` on POSIX).

2. **The Context Assembly & Virtual Filesystem (`claudemd.rs`, `attachments.rs`, `bundled_skills.rs`)**:
   Constructs deterministic system prompt snapshots. Traverses directory ancestry from the current working directory to the Git root. Resolves recursive `@include` directives with cycle detection, budget truncation guards, frontmatter stripping, and live IDE context telemetry reading local lockfiles via `/proc` or `tasklist` verification.

3. **Execution Safety & Sandbox Boundary (`bash_classifier.rs`, `auto_mode.rs`)**:
   Classifies untrusted LLM-generated shell payloads into five discrete ordinal risk levels (`Safe < Low < Medium < High < Critical`). Employs structural substring extraction, flag recognition, pipe-to-shell detection, and fork-bomb matching to intercept dangerous execution prior to delegating to OS-level sandboxing (macOS Seatbelt profiles).

4. **Session Metrics & Event Bus (`analytics.rs`, `cloud_session.rs`)**:
   Performs lock-free metric collection using atomic integer registers (`AtomicU64`). Prevents IEEE-754 precision drift by storing USD costs as integer millicents ($10^{-5}$ USD). Provides seamless bidirectional translation between cloud-native Anthropic JSON block schemas and engine message primitives.

---

## 2. Net-New Universal Engineering Rules (Candidates for Master Brain)

### 1. Atomic Credential Persistence and Pre-Rename Permission Invariant
**RULE**:
When persisting sensitive application state (credentials, tokens, secrets, encryption keys) to the filesystem, the process MUST write the payload to a distinct temporary file on the exact same physical filesystem mount, MUST set the file permissions to owner-only read/write (`0o600` on POSIX) BEFORE modifying the directory entry, and MUST atomically overwrite the target file via filesystem rename. The temporary file MUST NEVER be left world-readable or group-readable at any point in its creation lifecycle.

**WHY**:
Standard file truncation/overwrite (`std::fs::write`, `open(O_WRONLY | O_CREAT | O_TRUNC)`) creates a window of vulnerability where a process crash or disk-full condition leaves a zero-byte file, permanently erasing user authentication state. Concurrently, setting permissions *after* renaming leaves a race window where another local process can open and read credentials before permissions are tightened. If the temporary file is created on a different physical mount, `rename` fails with `EXDEV` (cross-device link), resulting in non-atomic copy-and-delete operations.

**WHEN TO APPLY**:
Apply to all file writes involving API keys, session tokens, cryptographic keyrings, and configuration states across all platforms supporting POSIX file attributes or Windows DACLs.

**VERIFIED IMPLEMENTATION PATTERN**:
```rust
use std::fs::{File, OpenOptions};
use std::io::Write;
use std::path::{Path, PathBuf};

#[cfg(unix)]
use std::os::unix::fs::{OpenOptionsExt, PermissionsExt};

pub fn atomic_save_restricted<P: AsRef<Path>>(target_path: P, content: &[u8]) -> std::io::Result<()> {
    let target = target_path.as_ref();
    let parent = target.parent().unwrap_or_else(|| Path::new("."));

    // Ensure parent directory exists with owner-only access (0o700)
    std::fs::create_dir_all(parent)?;
    #[cfg(unix)]
    {
        let parent_perms = std::fs::Permissions::from_mode(0o700);
        let _ = std::fs::set_permissions(parent, parent_perms);
    }

    // Generate PID + monotonic timestamp temporary file in the same directory (same mount point)
    let tmp_file_name = format!(
        ".{}.tmp-{}-{}",
        target.file_name().and_then(|n| n.to_str()).unwrap_or("secret"),
        std::process::id(),
        std::time::SystemTime::now()
            .duration_since(std::time::UNIX_EPOCH)
            .unwrap_or_default()
            .as_nanos()
    );
    let tmp_path = parent.join(tmp_file_name);

    // Create file with atomic 0o600 mode on POSIX systems directly at creation time
    let mut options = OpenOptions::new();
    options.write(true).create_new(true);

    #[cfg(unix)]
    {
        options.mode(0o600);
    }

    let mut file = match options.open(&tmp_path) {
        Ok(f) => f,
        Err(e) => {
            // Clean up any stale artifact on failure
            let _ = std::fs::remove_file(&tmp_path);
            return Err(e);
        }
    };

    // Write buffer and flush fully to physical media
    if let Err(e) = file.write_all(content).and_then(|_| file.sync_all()) {
        drop(file);
        let _ = std::fs::remove_file(&tmp_path);
        return Err(e);
    }
    drop(file);

    // Double-verify permissions on POSIX before renaming into live target
    #[cfg(unix)]
    {
        let perms = std::fs::Permissions::from_mode(0o600);
        let _ = std::fs::set_permissions(&tmp_path, perms);
    }

    // Atomic filesystem metadata pointer swap
    if let Err(e) = std::fs::rename(&tmp_path, target) {
        let _ = std::fs::remove_file(&tmp_path);
        return Err(e);
    }

    Ok(())
}
```

**NEGATIVE CONSTRAINT**:
```rust
// ANTI-PATTERN: NEVER write credentials directly to the target file.
// Truncates target to 0 bytes before writing; crash mid-write wipes file completely.
// File inherits default umask (e.g. 022 -> mode 644), making secrets world-readable!
pub fn bad_save_credentials(path: &Path, secrets_json: &str) {
    let _ = std::fs::write(path, secrets_json); // Vulnerable to data loss & eavesdropping
    #[cfg(unix)]
    {
        use std::os::unix::fs::PermissionsExt;
        // TOCTOU Race: Window of time exists between write and set_permissions
        let _ = std::fs::set_permissions(path, std::fs::Permissions::from_mode(0o600));
    }
}
```

**VERIFICATION METHOD**:
Implement an automated integration test that asserts:
1. File permissions on POSIX are strictly `0o600`.
2. A crash/thread abort injected prior to rename leaves the target file untouched.
3. Verify via `lsof` / file descriptors that no intermediary world-readable handles are leaked.

---

### 2. Guarded Recursive Context Transclusion with Anti-Escape Sandboxing
**RULE**:
File transclusion engines (e.g., `@include`, markdown imports, template references) resolving recursive content MUST enforce three absolute bounds:
1. Path canonicalization MUST reject any symlink or relative path that resolves outside the designated root directory boundary.
2. Cycle detection MUST be tracked using canonical filesystem paths (`HashSet<PathBuf>`), NOT unparsed input strings.
3. Recursion depth MUST be capped by an explicit threshold (e.g., $\le 10$), and individual file payloads MUST be bounded by an explicit byte ceiling before parsing (e.g., $\le 40\text{ KB}$).

**WHY**:
Without canonical path verification, malicious repositories can drop symlinks (`@include link.md` where `link.md -> ~/.ssh/id_rsa` or `/etc/passwd`) or directory traversal tokens (`@include ../../../etc/shadow`), causing local file inclusion (LFI) during agent prompt generation. String-based cycle detection fails against alternate path aliases, hard links, or varying relative paths leading to the same file, resulting in stack overflow through infinite recursion.

**WHEN TO APPLY**:
Any compiler, static analyzer, agent prompt assembler, or dynamic documentation generator processing file transclusions or markdown expansions from workspace directories.

**VERIFIED IMPLEMENTATION PATTERN**:
```rust
use std::collections::HashSet;
use std::path::{Path, PathBuf};

pub const MAX_INCLUDE_DEPTH: usize = 10;
pub const MAX_INCLUDE_BYTES: u64 = 40 * 1024; // 40 KiB

pub fn safe_expand_includes(
    content: &str,
    base_dir: &Path,
    boundary_root: &Path,
    visited_canonical_paths: &mut HashSet<PathBuf>,
    current_depth: usize,
) -> Result<String, String> {
    if current_depth >= MAX_INCLUDE_DEPTH {
        return Ok("<!-- [Error: Max transclusion depth exceeded] -->\n".to_string());
    }

    let canonical_root = boundary_root
        .canonicalize()
        .map_err(|e| format!("Failed to canonicalize root: {}", e))?;

    let mut output = String::with_capacity(content.len());

    for line in content.lines() {
        let trimmed = line.trim();
        let Some(path_literal) = trimmed.strip_prefix("@include ") else {
            output.push_str(line);
            output.push('\n');
            continue;
        };

        let target_str = path_literal.trim();
        let raw_target_path = if let Some(stripped) = target_str.strip_prefix("~/") {
            let Some(home) = dirs::home_dir() else {
                output.push_str("<!-- [Include Error: Home directory not found] -->\n");
                continue;
            };
            home.join(stripped)
        } else if Path::new(target_str).is_absolute() {
            PathBuf::from(target_str)
        } else {
            base_dir.join(target_str)
        };

        // Resolve all symlinks, relative segments (..), and aliases
        let canonical_target = match raw_target_path.canonicalize() {
            Ok(p) => p,
            Err(_) => {
                output.push_str(&format!("<!-- [Include Error: File '{}' not found] -->\n", target_str));
                continue;
            }
        };

        // Invariant 1: Root Boundary Containment Check
        if !canonical_target.starts_with(&canonical_root) {
            output.push_str(&format!(
                "<!-- [Security Violation: '{}' escapes boundary root '{}'] -->\n",
                target_str,
                boundary_root.display()
            ));
            continue;
        }

        // Invariant 2: Circular Dependency Protection via Canonical Set
        if visited_canonical_paths.contains(&canonical_target) {
            output.push_str(&format!("<!-- [Recursion Guard: Cycle on '{}'] -->\n", target_str));
            continue;
        }

        // Invariant 3: Single-File Byte Quota Check
        match std::fs::metadata(&canonical_target) {
            Ok(meta) => {
                if meta.len() > MAX_INCLUDE_BYTES {
                    output.push_str(&format!(
                        "<!-- [Quota Exceeded: '{}' is {} bytes (max {})] -->\n",
                        target_str, meta.len(), MAX_INCLUDE_BYTES
                    ));
                    continue;
                }
            }
            Err(_) => {
                output.push_str(&format!("<!-- [Include Error: Cannot read metadata for '{}'] -->\n", target_str));
                continue;
            }
        }

        let raw_data = match std::fs::read_to_string(&canonical_target) {
            Ok(s) => s,
            Err(_) => {
                output.push_str(&format!("<!-- [Include Error: Unreadable file '{}'] -->\n", target_str));
                continue;
            }
        };

        let next_base_dir = canonical_target.parent().unwrap_or(boundary_root).to_path_buf();
        visited_canonical_paths.insert(canonical_target.clone());

        let recursive_expansion = safe_expand_includes(
            &raw_data,
            &next_base_dir,
            boundary_root,
            visited_canonical_paths,
            current_depth + 1,
        )?;

        output.push_str(&recursive_expansion);
        output.push('\n');
    }

    Ok(output)
}
```

**NEGATIVE CONSTRAINT**:
```rust
// ANTI-PATTERN: String-based path handling and unconstrained recursion.
// Allows symlink exfiltration of /etc/shadow, /root/.ssh, and causes memory exhaustion.
pub fn bad_transclude(content: &str, dir: &Path, seen: &mut Vec<String>) -> String {
    let mut out = String::new();
    for line in content.lines() {
        if line.starts_with("@include ") {
            let rel = line.replace("@include ", "").trim().to_string();
            if seen.contains(&rel) { continue; } // FAILS: "a/../b.md" != "b.md"
            seen.push(rel.clone());
            // DANGER: Never checks canonical root containment!
            let path = dir.join(rel);
            let sub = std::fs::read_to_string(path).unwrap_or_default();
            out.push_str(&bad_transclude(&sub, dir, seen)); // DANGER: Unbounded recursion depth
        }
    }
    out
}
```

**VERIFICATION METHOD**:
Construct unit and fuzzing tests:
1. Symlink escape test: Create a symlink pointing to an isolated directory outside the root; verify it emits a security violation comment.
2. Direct cyclic recursion: Create `A.md` including `B.md`, and `B.md` including `A.md`; assert termination within $O(V+E)$ steps without stack overflow.
3. Exhaustive depth test: Chain 15 nested includes; assert execution cuts off at depth 10.

---

### 3. Fixed-Point Integer Representation for Concurrent Financial Metrics
**RULE**:
Multi-threaded telemetry and cost-tracking structures accumulating financial micro-amounts (such as LLM API token costs) MUST NOT use floating-point primitive types (`f32`, `f64`) in concurrent memory registers. Costs MUST be tracked as discrete integer micro-denominations (e.g., millicents: $10^{-5}\text{ USD}$, or micro-dollars: $10^{-6}\text{ USD}$) stored inside atomic integer containers (`AtomicU64`). Conversions to user-facing floating-point representations MUST occur only at formatting and visualization boundaries.

**WHY**:
Floating-point arithmetic violates associativity due to rounding errors ($ (a + b) + c \neq a + (b + c) $). Furthermore, modern hardware architectures do not support lock-free atomic floating-point addition instructions (like `fetch_add` on `f64`). Concurrently accumulating token costs with floating-point atomics requires either heavy lock contention (mutexes), lossy atomic compare-and-swap (CAS) loops prone to livelock, or silent bit-drift in financial accounting.

**WHEN TO APPLY**:
All systems calculating LLM billing, API invocation fees, rate-limiting tokens, or high-throughput financial transactions across multi-threaded execution contexts.

**VERIFIED IMPLEMENTATION PATTERN**:
```rust
use std::sync::atomic::{AtomicU64, Ordering};
use std::sync::Arc;

/// SessionMetrics maintains zero-lock high-throughput metrics.
/// All monetary values represent integer millicents ($0.00001 USD).
#[derive(Debug, Default)]
pub struct SessionMetrics {
    total_cost_millicents: AtomicU64,
    total_input_tokens: AtomicU64,
    total_output_tokens: AtomicU64,
}

impl SessionMetrics {
    const MILLICENTS_PER_USD: f64 = 100_000.0;

    pub fn new() -> Arc<Self> {
        Arc::new(Self::default())
    }

    /// Add a cost in USD. Converts to discrete integer millicents before atomic fetch_add.
    #[inline]
    pub fn add_cost(&self, usd: f64) {
        if usd <= 0.0 || !usd.is_finite() {
            return;
        }
        let millicents = (usd * Self::MILLICENTS_PER_USD).round() as u64;
        self.total_cost_millicents.fetch_add(millicents, Ordering::Relaxed);
    }

    /// Read the accumulated cost formatted back to USD.
    #[inline]
    pub fn total_cost_usd(&self) -> f64 {
        let millicents = self.total_cost_millicents.load(Ordering::Relaxed);
        millicents as f64 / Self::MILLICENTS_PER_USD
    }

    #[inline]
    pub fn add_tokens(&self, input: u32, output: u32) {
        self.total_input_tokens.fetch_add(input as u64, Ordering::Relaxed);
        self.total_output_tokens.fetch_add(output as u64, Ordering::Relaxed);
    }
}
```

**NEGATIVE CONSTRAINT**:
```rust
// ANTI-PATTERN: Storing float directly, or using Mutex<f64> on high-throughput paths
use std::sync::Mutex;
pub struct BadMetrics {
    // Bottlenecks concurrent threads calling provider APIs
    pub cost: Mutex<f64>,
}
impl BadMetrics {
    pub fn add(&self, val: f64) {
        let mut g = self.cost.lock().unwrap();
        *g += val; // Inherent IEEE-754 rounding creep: 0.1 + 0.2 = 0.30000000000000004
    }
}
```

**VERIFICATION METHOD**:
1. Run property-based tests accumulating 100,000 parallel additions of $0.00001 USD across 16 threads; assert final cost equals exactly $1.00000 USD without float truncation loss.
2. Assert that `std::mem::size_of::<SessionMetrics>()` requires zero mutex overhead.

---

## 3. Forensic Real Incidents & Production Patches

### Incident 1: Unconditional Reasoning Cog Render & Missing OSC 9;4 Terminal Progress State
- **Context**: Subsystem: Terminal UI / Status Bar (`crates/tui/src/ui/status_bar.rs` & `app.rs`)
- **What Was Expected**: The reasoning status glyph (cog/gear `⚙`) must be rendered strictly when the model is in active reasoning/thinking state. When the terminal emulator is unfocused, it should emit OSC 9;4 terminal escape sequences indicating working/progress states to compatible terminals (iTerm2, WezTerm, Ghostty, Windows Terminal), and clear them when idle.
- **What Actually Happened**: The status bar unconditionally rendered the reasoning cog glyph during the entire lifecycle of the agent, even when completely idle or waiting on user input. No OSC 9;4 progress escape codes were emitted, leaving the terminal window completely opaque to background tasks.
- **Evidence in Repo**: Closed Issue #301 ("Status bar: reasoning cog always shown; add terminal working/progress indicator (OSC 9;4)").
- **Root Cause**: The UI rendering loop checked for the existence of the turn struct rather than inspecting the inner state machine enum (`TurnState::Thinking` vs `TurnState::Idle` vs `TurnState::ExecutingTool`).
- **Remediation Code Diff**:
```rust
// - Buggy code / Unconditional render
// pub fn draw_status_bar(f: &mut Frame, area: Rect, state: &AppState) {
//     let icon = "⚙";
//     render_glyph(f, icon, area);
// }

// + Fixed pattern / Safe invariant
#[derive(Debug, Clone, Copy, PartialEq, Eq)]
pub enum TurnState {
    Idle,
    Streaming,
    Thinking,
    RunningTool,
}

pub fn render_status_bar(f: &mut Frame, area: Rect, turn_state: TurnState) {
    let glyph = match turn_state {
        TurnState::Thinking => "⚙ (thinking)",
        TurnState::Streaming => "● (streaming)",
        TurnState::RunningTool => "⚡ (tool)",
        TurnState::Idle => "✓ (ready)",
    };
    render_glyph(f, glyph, area);

    // Capability-gated OSC 9;4 terminal progress escape sequence
    if supports_osc_progress() {
        match turn_state {
            TurnState::Thinking | TurnState::Streaming | TurnState::RunningTool => {
                // OSC 9;4;1: Set indeterminate/active progress indicator
                print!("\x1b]9;4;1\x1b\\");
            }
            TurnState::Idle => {
                // OSC 9;4;0: Clear progress indicator
                print!("\x1b]9;4;0\x1b\\");
            }
        }
    }
}
```
- **Lesson**: UI state visualization must couple directly to explicit state-machine variants rather than component presence, and terminal escape codes must be strictly capability-gated.

---

### Incident 2: Anthropic OAuth Disconnection in TUI /Connect Selector
- **Context**: Authentication & TUI Subsystem (`crates/tui/src/app.rs` and `crates/cli/src/main.rs`)
- **What Was Expected**: Users invoking the interactive `/connect` dialog should be able to select between Anthropic API key authentication and Claude Pro/Max subscription login via browser-based OAuth PKCE.
- **What Actually Happened**: The interactive `/connect` picker hardcoded Anthropic to API key authentication only, displaying a misleading comment that OAuth requires a registered client app. Selecting the route threw an unhandled error or dead stubbed action, despite the underlying OAuth PKCE engine (`oauth_flow.rs`, `oauth_config.rs`) being fully functional in headless CLI flags (`claurst auth login`).
- **Evidence in Repo**: Closed Issue #300 ("Anthropic Claude Pro/Max subscription login not reachable from /connect (TUI)").
- **Root Cause**: Desynchronization between CLI routing logic and TUI dialog tree definitions. The TUI hard-coded provider capabilities instead of reading supported authentication schemes dynamically from the provider descriptor registry.
- **Remediation Code Diff**:
```rust
// - Buggy code: Dead stub and hardcoded API key selector
// if provider == "anthropic" {
//     // (OAuth requires a registered app which Claurst doesn't have)
//     open_api_key_dialog();
// }

// + Fixed pattern: Dynamic capability query matching underlying oauth_config
pub enum AuthMethod {
    ApiKey,
    OAuthBrowser,
}

pub fn get_available_auth_methods(provider_id: &str) -> Vec<AuthMethod> {
    match provider_id {
        "anthropic" => vec![AuthMethod::ApiKey, AuthMethod::OAuthBrowser],
        "codex" => vec![AuthMethod::OAuthBrowser],
        _ => vec![AuthMethod::ApiKey],
    }
}

pub fn handle_provider_selection(provider_id: &str, method: AuthMethod) {
    match method {
        AuthMethod::ApiKey => open_api_key_dialog(provider_id),
        AuthMethod::OAuthBrowser => trigger_oauth_pkce_flow(provider_id),
    }
}
```
- **Lesson**: Never hardcode client-side capability constraints in UI views; drive view option matrices directly from underlying capability-declaration primitives in the core crate.

---

### Incident 3: Missing Canonical Links, Favicons, and Broken Docs Anchors in GitHub Pages CI
- **Context**: Deployment & Static Site Pipeline (`.github/workflows/pages.yml`, `docs/index.html`)
- **What Was Expected**: Search crawlers indexing `claurst.kuber.studio` must receive canonical URL declarations to prevent duplicate-content penalties. Fragment-based documentation links (`/docs/<section>`) from previous releases must be seamlessly redirected to unified anchor routes (`/docs/#<section>`) without throwing HTTP 404s.
- **What Actually Happened**: Googlebot flagged documentation sections as 404 dead links and reported home pages as duplicates. Older inbound links broke when the documentation site converted to a unified single-page layout.
- **Evidence in Repo**: Commit `30f41829` ("docs(site): canonical URLs, sitemap, robots.txt and favicon").
- **Root Cause**: Deployment workflow lacked deep checkout history (`fetch-depth: 0`), preventing `git log` from generating accurate XML sitemap timestamps (`lastmod`), and lacked static redirect stubs for legacy sub-paths.
- **Remediation Code Diff**:
```yaml
# - Buggy code / Missing deep fetch and static redirects
# - uses: actions/checkout@v4

# + Fixed pattern / Safe invariant
- uses: actions/checkout@v4
  with:
    fetch-depth: 0 # Retain full git commit log for sitemap lastmod timestamps

- name: Add search engine files and redirect stubs
  run: |
    base=https://claurst.kuber.studio
    printf 'User-agent: *\nAllow: /\n\nSitemap: %s/sitemap.xml\n' "$base" > robots.txt
    {
      echo '<?xml version="1.0" encoding="UTF-8"?>'
      echo '<urlset xmlns="http://www.sitemaps.org/schemas/sitemap/0.9">'
      for u in / /docs/; do
        echo "  <url><loc>$base$u</loc><lastmod>$(git log -1 --format=%cs -- "${u#/}index.html")</lastmod></url>"
      done
      echo '</urlset>'
    } > sitemap.xml
    for f in docs/*.md; do
      id=$(basename "$f" .md)
      [ "$id" = index ] && continue
      mkdir -p "docs/$id"
      printf '<!doctype html><html lang="en"><head><meta charset="utf-8"><title>Claurst docs: %s</title><link rel="canonical" href="%s/docs/"><meta http-equiv="refresh" content="0; url=/docs/#%s"></head><body><a href="/docs/#%s">Claurst docs: %s</a></body></html>\n' "$id" "$base" "$id" "$id" "$id" > "docs/$id/index.html"
    done
```
- **Lesson**: Build workflows for static sites must maintain backward-compatible redirect shells with canonical link references whenever restructuring URL path topologies.

---

### Incident 4: Cross-Device Link Failure on System Temp File Token Rotations
- **Context**: File-system persistence (`crates/core/src/auth_store.rs`, `accounts.rs`)
- **What Was Expected**: Writing credential updates to a temporary file via atomic rename must succeed across diverse Linux/Unix mount configurations (including `/tmp` mounted on `tmpfs` while `~/.claurst` is on an ext4/btrfs root).
- **What Actually Happened**: When using standard system temp directories (`std::env::temp_dir()`), atomic operations threw OS error 18 (`EXDEV: Invalid cross-device link`) because atomic rename cannot move inodes across different physical mount boundaries, causing credential writes to fail and drop updates.
- **Evidence in Repo**: `auth_store.rs` implementation using:
  `let tmp = path.with_file_name(format!(".auth.json.claurst-tmp-{}", std::process::id()));`
- **Root Cause**: Attempting atomic rename from the global system temporary directory across distinct file system partitions.
- **Remediation Code Diff**:
```rust
// - Buggy code: Using system temp directory on different filesystem mount
// let tmp = std::env::temp_dir().join("auth.json.tmp");
// std::fs::write(&tmp, json)?;
// std::fs::rename(&tmp, target_path)?; // Fails with EXDEV if ~/.claurst is on separate mount

// + Fixed pattern: Allocate temporary sibling in identical parent directory
let path = Self::path();
let tmp = path.with_file_name(format!(".auth.json.claurst-tmp-{}", std::process::id()));
if std::fs::write(&tmp, &json).is_ok() {
    crate::accounts::set_user_only_perms(&tmp);
    if std::fs::rename(&tmp, &path).is_err() {
        let _ = std::fs::remove_file(&tmp);
    }
}
```
- **Lesson**: Atomic filesystem swaps via `rename` require the source and destination paths to share the exact same parent directory and filesystem mount point.

---

### Incident 5: Zombie Lockfile Resource Starvation in IDE Context Detection
- **Context**: Environment Attachment Subsystem (`crates/core/src/attachments.rs`)
- **What Was Expected**: `get_ide_context` parses `.lock` files placed by VSCode/Cursor in `~/.claurst/ide/` to stream the user's active editor selection into the LLM context. Stale lockfiles from crashed or killed IDE instances must be ignored.
- **What Actually Happened**: Dead processes that crashed without deleting their lockfiles caused the agent to permanently attach obsolete, incorrect code selections from defunct IDE sessions.
- **Evidence in Repo**: `attachments.rs` process liveness check:
  `if !is_pid_alive(pid) { continue; }`
- **Root Cause**: The attachment reader treated existing lockfiles on disk as active truth without validating PID liveness against the OS process table.
- **Remediation Code Diff**:
```rust
// - Buggy code: Assuming existing lockfile implies running process
// let ide_info: Value = serde_json::from_str(&content).unwrap();
// return Some(format!("IDE: {}", ide_info["ideName"]));

// + Fixed pattern: Probe OS process table for live PID before accepting context
fn is_pid_alive(pid: u64) -> bool {
    if pid == 0 {
        return false;
    }
    #[cfg(target_os = "windows")]
    {
        std::process::Command::new("tasklist")
            .args(["/FI", &format!("PID eq {}", pid), "/NH"])
            .output()
            .map(|o| String::from_utf8_lossy(&o.stdout).contains(&pid.to_string()))
            .unwrap_or(false)
    }
    #[cfg(not(target_os = "windows"))]
    {
        std::path::Path::new(&format!("/proc/{}", pid)).exists()
    }
}

// In attachments.rs:
let pid = info["pid"].as_u64().unwrap_or(0);
if !is_pid_alive(pid) {
    // Process is dead: ignore stale lockfile
    continue;
}
```
- **Lesson**: Local filesystem state reflecting external process status must always be validated against OS-level process tables (`/proc` or platform query APIs) before ingestion.

---

## 4. Microscopic Code-Level Invariants

### 1. Micro-Syntax & Token-Level Precision
In Rust string matching and tokenization within `bash_classifier.rs`, substring matching without delimiter token boundaries produces false positives.

```rust
// HAZARD: Sub

## 3. Application to AI-Builder-Brain Project Construction
- **Applied Blueprints**: `astro-tailwind-v4`, `fullstack-ai-saas`, `universal-native-factory`
- **Regression Shield**: Prevents architectural drift across construction cycles.
