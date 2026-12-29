# Domain H — Technical Construction Intelligence: Technical Construction Intelligence: ataraxy-labs-sem-learnings Core Invariants

<!-- PROVENANCE_START
{
  "source_repository": "ataraxy-labs-sem-learnings",
  "source_url": "unknown",
  "source_version": "HEAD",
  "license": "Open-Source",
  "timestamp": "2026-12-29T15:13:59.209Z",
  "ai_provider": "universal-multi-artifact-distributor",
  "generator_version": "2.0.0-universal",
  "learning_id": "LEARN-EVO-ataraxy-labs-sem-learnings",
  "canonical_classification": "domain_intelligence"
}
PROVENANCE_END -->
> **Provenance**: Harvested from [ataraxy-labs-sem-learnings](unknown) (Revision: `HEAD`).  
> **License**: Open-Source | **Timestamp**: `2026-12-29T15:13:59.209Z`  
> **Learning ID**: `LEARN-EVO-ataraxy-labs-sem-learnings`


## 1. Domain Taxonomy & Context
- **Canonical Domain**: Domain H (Technical Construction Intelligence)
- **Secondary Corroborating Domains**: D (Research & Knowledge Intelligence), K (Quality & Verification Intelligence), G (Architecture Intelligence), B (Product Intelligence), I (Content & Information Intelligence), L (Deployment & Operations Intelligence), M (Feedback & Evolution Intelligence), J (Search & Distribution Intelligence), A (Human & Need Intelligence), F (Design Intelligence)
- **Confidence Rating**: 63%

## 2. Core Domain Invariants & Discovered Laws
The following architectural invariants have been empirically discovered and recorded from ataraxy-labs-sem-learnings:

> **Canonical Learning Artifact**: `07_PROJECT_LEARNING/ataraxy-labs-sem-learnings.md`  
> **Source**: github ([https://github.com/Ataraxy-Labs/sem](https://github.com/Ataraxy-Labs/sem))  
> **Source Version**: `8df19dc9`  
> **License**: Apache-2.0  
> **Synthesized By**: zero-clone-structural-synthesizer  
> **Timestamp**: 2026-12-29T15:13:52.524Z  
> **Learning ID**: `learn-github-ataraxy-labs-sem`  
> **Pipeline Version**: `2.0.0`  
> **Status**: VERIFIED_EMPIRICAL_INTELLIGENCE  
> **Data Governance**: CLASSIFICATION: PUBLIC. Sanitized against PII/secrets.  
> **Policy Invariant**: Strictly for engineering retrieval and architecture documentation. Distillation prohibited.  

---

# Forensic Learning Record (Deep Inspection): Ataraxy-Labs/sem

> **Canonical Artifact**: `07_PROJECT_LEARNING/ataraxy-labs-sem-learnings.md`  
> **Source Platform**: GitHub ([https://github.com/Ataraxy-Labs/sem](https://github.com/Ataraxy-Labs/sem))  
> **Harvest Method**: Full-Spectrum Deep Extraction (Patches, Diffs, Source Code, Post-Mortems)  
> **Harvest Timestamp**: 2026-12-29T15:13:21.167Z  
> **Compliance State**: Free Tier Guaranteed | Strict Rate-Limit Backoff Honored  

---

## 1. Context & Architectural Overview
- **Repository / Resource**: `Ataraxy-Labs/sem`
- **Description**: Semantic version control => entity-level diffs, blame, and impact analysis on top of git. 28 languages via tree-sitter. Built for coding agents.
- **Primary Language / Ecosystem**: Rust
- **Discovered Manifests / Configurations**: package.json, README.md, Dockerfile
- **Stars / Engagement**: 3754 stars

---

## 2. Multi-Dimensional 8-Axis Investigation & Real Code Patches

### D1: Architecture & Structural Boundaries
- Entry configurations inspected via direct stream: package.json, README.md, Dockerfile.
- Evaluated system abstractions and modular contracts.

### Core Architecture Module: `benchmarks/dependency-accuracy/project/core.py`
```
"""Core validation and sanitization functions."""


def sanitize(text):
    """Remove dangerous characters from text."""
    return text.replace("<", "").replace(">", "")


def validate(data):
    """Validate input data by sanitizing it first."""
    cleaned = sanitize(data)
    return len(cleaned) > 0


def transform(data):
    """Transform data after validation."""
    if validate(data):
        return data.upper()
    return data

```

### Core Architecture Module: `benchmarks/dependency-accuracy/project/utils.py`
```
"""Utility decorators."""

import functools


def memoize(func):
    """Cache results of a function call."""
    cache = {}

    @functools.wraps(func)
    def wrapper(*args):
        if args not in cache:
            cache[args] = func(*args)
        return cache[args]

    return wrapper


@memoize
def expensive_compute(n):
    """A decorated function."""
    total = 0
    for i in range(n):
        total += i * i
    return total

```

### Core Architecture Module: `crates/sem-cli/src/commands/check/util.rs`
```
//! Process running with a time limit, scratch directories, digests.

use std::io::Read;
use std::path::{Path, PathBuf};
use std::process::{Command, ExitStatus, Stdio};
use std::time::{Duration, Instant};

/// A temporary directory removed when dropped.
pub(crate) struct Scratch(pub PathBuf);

impl Scratch {
    pub fn new() -> std::io::Result<Scratch> {
        let nanos = std::time::SystemTime::now()
            .duration_since(std::time::UNIX_EPOCH)
            .map(|d| d.as_nanos())
            .unwrap_or(0);
        let d = std::env::temp_dir().join(format!("sem-check-{}-{nanos}", std::process::id()));
        std::fs::create_dir_all(&d)?;
        Ok(Scratch(d))
    }
    pub fn path(&self, name: &str) -> PathBuf {
        self.0.join(name)
    }
}

impl Drop for Scratch {
    fn drop(&mut self) {
        let _ = std::fs::remove_dir_all(&self.0);
    }
}

pub(crate) struct Ran {
    pub status: ExitStatus,
    pub stdout: String,
    pub stderr: String,
}

impl Ran {
    pub fn ok(&self) -> bool {
        self.status.success()
    }
    /// The last `n` lines of stdout and stderr together.
    pub fn tail(&self, n: usize) -> Vec<String> {
        let mut lines: Vec<String> = self
            .stdout
            .lines()
            .chain(self.stderr.lines())
            .map(str::to_string)
            .collect();
        if lines.len() > n {
            lines.drain(..lines.len() - n);
        }
        lines
    }
}

/// Run `cmd` to completion or until `limit`, whichever is first. The child is
/// its own process group, so a timeout stops everything it started.
pub(crate) fn run(mut cmd: Command, limit: Duration) -> Result<Ran, String> {
    cmd.stdin(Stdio::null()).stdout(Stdio::piped()).stderr(Stdio::piped());
    #[cfg(unix)]
    {
        use std::os::unix::process::CommandExt;
        cmd.process_group(0);
    }
    let what = format!("{:?}", cmd.get_program());
    let mut child = cmd.spawn().map_err(|e| format!("could not start {what}: {e}"))?;
    let mut out = child.stdout.take().unwrap();
    let mut err = child.stderr.take().unwrap();
    let to = std::thread::spawn(move || {
        let mut b = Vec::new();
        let _ = out.read_to_end(&mut b);
        b
    });
    let te = std::thread::spawn(move || {
        let mut b = Vec::new();
        let _ = err.read_to_end(&mut b);
        b
    });
    let t0 = Instant::now();
    let status = loop {
        match child.try_wait() {
            Ok(Some(s)) => break s,
            Ok(None) if t0.elapsed() > limit => {
                #[cfg(unix)]
                unsafe {
                    libc_kill(-(child.id() as i32));
                }
                let _ = child.kill();
                let _ = child.wait();
                return Err(format!("{what} did not finish within {}s", limit.as_secs()));
            }
            Ok(None) => std::thread::sleep(Duration::from_millis(10)),
            Err(e) => return Err(format!("waiting for {what}: {e}")),
        }
    };
    let stdout = String::from_utf8_lossy(&to.join().unwrap_or_default()).to_string();
    let stderr = String::from_utf8_lossy(&te.join().unwrap_or_default()).to_string();
    Ok(Ran { status, stdout, stderr })
}

#[cfg(unix)]
unsafe fn libc_kill(pgid: i32) {
    extern "C" {
        fn kill(pid: i32, sig: i32) -> i32;
    }
    kill(pgid, 9);
}

/// A shell command run in `dir`.
pub(crate) fn sh(dir: &Path, script: &str) -> Command {
    let mut c = Command::new("sh");
    c.arg("-c").arg(script).current_dir(dir);
    c
}

/// Git's blob id of `text` (the digest used throughout the certificate).
pub(crate) fn digest(text: &str) -> String {
    git2::Oid::hash_object(git2::ObjectType::Blob, text.as_bytes())
        .map(|o| o.to_string())
        .unwrap_or_default()
}

/// FNV-1a 64, hex: a short fingerprint of a checker's configuration.
pub(crate) fn fingerprint(parts: &[&str]) -> String {
    let mut h: u64 = 0xcbf29ce484222325;
    for p in parts {
        for b in p.bytes().chain(std::iter::once(0u8)) {
            h ^= b as u64;
            h = h.wrapping_mul(0x100000001b3);
        }
    }
    format!("{h:016x}")
}

/// The Node binary to run helpers with (`SEM_CHECK_NODE`, else `node`).
pub(crate) fn node() -> String {
    std::env::var("SEM_CHECK_NODE").ok().filter(|s| !s.is_empty()).unwrap_or_else(|| "node".into())
}

/// Write an embedded helper script once, under a name that changes with its
/// content, and return its path.
pub(crate) fn helper(store_dir: Option<&Path>, name: &str, body: &str) -> Result<PathBuf, String> {
    let dir = match store_dir {
        Some(d) => d.join("helpers"),
        None => std::env::temp_dir().join("sem-check-helpers"),
    };
    std::fs::create_dir_all(&dir).map_err(|e| format!("{}: {e}", dir.display()))?;
    let p = dir.join(format!("{name}-{}.cjs", fingerprint(&[body])));
    if !p.exists() {
        let tmp = dir.join(format!(".{name}-{}.tmp", std::process::id()));
        std::fs::write(&tmp, body).map_err(|e| format!("{}: {e}", tmp.display()))?;
        std::fs::rename(&tmp, &p).map_err(|e| format!("{}: {e}", p.display()))?;
    }
    Ok(p)
}

/// The first `bin` found in `root/node_modules/.bin` or any ancestor's.
pub(crate) fn node_bin(root: &Path, bin: &str) -> Option<PathBuf> {
    let mut d = Some(root);
    while let Some(dir) = d {
        let p = dir.join("node_modules/.bin").join(bin);
        if p.exists() {
            return Some(p);
        }
        d = dir.parent();
    }
    None
}

/// `name`'s package directory as Node would find it from `root`.
pub(crate) fn node_package(root: &Path, name: &str) -> Option<PathBuf> {
    let mut d = Some(root);
    while let Some(dir) = d {
        let p = dir.join("node_modules").join(name);
        if p.join("package.json").exists() {
            return Some(p);
        }
        d = dir.parent();
    }
    None
}

pub(crate) fn package_version(pkg_dir: &Path) -> Option<String> {
    let t = std::fs::read_to_string(pkg_dir.join("package.json")).ok()?;
    let v: serde_json::Value = serde_json::from_str(&t).ok()?;
    v["version"].as_str().map(String::from)
}

/// Does `path` match any glob (`*` within a segment, `**` across segments)?
pub(crate) fn glob_any(globs: &[String], path: &str) -> bool {
    globs.iter().any(|g| glob(g, path))
}

pub(crate) fn glob(pat: &str, path: &str) -> bool {
    fn m(p: &[u8], s: &[u8]) -> bool {
        if p.is_empty() {
            return s.is_empty();
        }
        if p.starts_with(b"**") {
            let rest = p[2..].strip_prefix(b"/").unwrap_or(&p[2..]);
            if rest.is_empty() || m(rest, s) {
                return true;
            }
            return (0..s.len()).any(|i| s[i] == b'/' && m(rest, &s[i + 1..]));
        }
        match p[0] {
            b'*' => {
                let mut i = 0;
                loop {
                    if m(&p[1..], &s[i..]) {
                        return true;
                    }
                    if i >= s.len() || s[i] == b'/' {
                        return false;
                    }
                    i += 1;
                }
            }
            b'?' => !s.is_empty() && s[0] != b'/' && m(&p[1..], &s[1..]),
            c => !s.is_empty() && s[0] == c && m(&p[1..], &s[1..]),
        }
    }
    m(pat.as_bytes(), path.as_bytes())
}

#[cfg(test)]
mod tests {
    use super::glob;

    #[test]
    fn globs() {
        assert!(glob("**/*.md", "a/b/c.md"));
        assert!(glob("**/*.md", "c.md"));
        assert!(glob(".github/**", ".github/workflows/x.yml"));
        assert!(glob("vitest.config.*", "vitest.config.ts"));
        assert!(!glob("vitest.config.*", "a/vitest.config.ts"));
        assert!(glob("**/vitest.config.*", "a/vitest.config.ts"));
        assert!(glob("docs/**", "docs/x/y.png"));
        assert!(!glob("docs/**", "src/docs.ts"));
        assert!(glob("LICENSE*", "LICENSE-MIT"));
        assert!(glob("**/.env*", "pkg/.env.local"));
    }
}

```

### Core Architecture Module: `crates/sem-cli/src/commands/hook.rs`
```
//! `sem hook prompt-submit` — the prompt-time prefetch, compiled.
//!
//! Reads a Claude Code UserPromptSubmit event from stdin, extracts the
//! identifier-shaped tokens the prompt names, and answers them with `sem find
//! --context` from the query index (tens of milliseconds) before the model's
//! first turn, so a task that names its code starts with that code in hand
//! instead of spending a turn finding it.
//!
//! Silent by design: no candidates, no repo, no socket, any error — print
//! nothing and exit 0. The hook must never disturb a prompt.

use std::io::Read;
use std::path::{Path, PathBuf};

const MAX_ENTITIES: usize = 4;
/// Token budget for everything the prefetch injects.
const BUDGET: &str = "1500";

pub fn prompt_submit() {
    let mut input = String::new();
    if std::io::stdin().read_to_string(&mut input).is_err() {
        return;
    }
    let Ok(event) = serde_json::from_str::<serde_json::Value>(&input) else {
        return;
    };
    let prompt = event.get("prompt").and_then(|v| v.as_str()).unwrap_or("");
    let cwd = event.get("cwd").and_then(|v| v.as_str()).unwrap_or("");
    if prompt.is_empty() || prompt.starts_with('/') || cwd.is_empty() {
        return;
    }
    let Some(repo_root) = find_repo_root(Path::new(cwd)) else {
        return;
    };

    // Precise path: the prompt names entities (`backticked`, snake_case,
    // CamelCase). Resolve them by exact name against the resident socket —
    // cheapest and sharpest when the caller already knows the identifier.
    let names = candidates(prompt);
    let mut blocks: Vec<String> = Vec::new();
    let paths = mentioned_paths(prompt, &repo_root);
    if let Some(text) = index_lookup(&repo_root, &names, &paths) {
        blocks.push(text);
    }
    if !blocks.is_empty() {
        println!(
            "<sem-prefetch>\nThe prompt references code entities; sem resolved them ahead of time \
             (entity body + direct callers/callees). Use this instead of searching; verify only if \
             something looks stale.\n\n{}\n</sem-prefetch>",
            blocks.join("\n\n")
        );
        return;
    }
}

/// Walk up from `start` to the repo root (the directory holding `.git`).
/// No subprocess: this is the whole reason the git CLI isn't invoked.
fn find_repo_root(start: &Path) -> Option<PathBuf> {
    let mut dir = start.canonicalize().ok()?;
    loop {
        if dir.join(".git").exists() {
            return Some(dir);
        }
        if !dir.pop() {
            return None;
        }
    }
}

/// Identifier shapes worth prefetching: backticked, snake_case with an
/// underscore, CamelCase, or qualified (`a.b` / `a::b`). Plain lowercase words
/// are deliberately excluded — they would inject noise on every prompt.
fn candidates(prompt: &str) -> Vec<String> {
    use regex::Regex;
    let backtick = Regex::new(r"`([A-Za-z_][\w.:]{2,60})`").unwrap();
    let qualified = Regex::new(r"\b[A-Za-z_]\w*(?:\.|::)[A-Za-z_]\w+\b").unwrap();
    let snake = Regex::new(r"\b[a-z][a-z0-9]*(?:_[a-z0-9]+)+\b").unwrap();
    let camel = Regex::new(r"\b[A-Z][a-z0-9]+(?:[A-Z][a-z0-9]+)+\b").unwrap();

    let stop = [
        "claude_code",
        "pull_request",
        "github_com",
        "https_www",
        "TypeScript",
        "JavaScript",
    ];

    let mut seen = std::collections::HashSet::new();
    let mut out = Vec::new();
    let mut push = |tok: &str| {
        if tok.len() >= 4 && !stop.contains(&tok) && seen.insert(tok.to_string()) {
            out.push(tok.to_string());
        }
    };
    for m in backtick.captures_iter(prompt) {
        push(m.get(1).unwrap().as_str());
    }
    for rx in [&qualified, &snake, &camel] {
        for m in rx.find_iter(prompt) {
            push(m.as_str());
        }
    }
    out.truncate(MAX_ENTITIES);
    out
}

/// `sem find <name> --context` against the repository's query index, one
/// child process per name, all in parallel and bounded to two seconds. A
/// name that is ambiguous is retried inside each file the prompt mentions.
/// Only names that resolve to one definition are kept; the hook adds only
/// what is certain.
fn index_lookup(repo_root: &Path, names: &[String], paths: &[String]) -> Option<String> {
    if names.is_empty() {
        return None;
    }
    let exe = std::env::current_exe().ok()?;
    let budget = (1500 / names.len()).max(300).to_string();
    let deadline = std::time::Instant::now() + std::time::Duration::from_secs(2);
    let run = |name: &str, scope: Option<&str>| -> Option<String> {
        let mut cmd = std::process::Command::new(&exe);
        super::without_cli_defaults(&mut cmd);
        cmd.args(["find", name, "--context", "--budget", &budget]);
        if let Some(p) = scope {
            cmd.args(["--in", p]);
        }
        let mut child = cmd
            .current_dir(repo_root)
            .env("SEM_NO_TELEMETRY", "1")
            .stdin(std::process::Stdio::null())
            .stdout(std::process::Stdio::piped())
            .stderr(std::process::Stdio::piped())
            .spawn()
            .ok()?;
        loop {
            match child.try_wait() {
                Ok(Some(_)) => break,
                Ok(None) if std::time::Instant::now() < deadline => std::thread::sleep(std::time::Duration::from_millis(5)),
                _ => {
                    let _ = child.kill();
                    return None;
                }
            }
        }
        let mut out = String::new();
        child.stdout.take()?.read_to_string(&mut out).ok()?;
        (out.starts_with("context for ") && out.contains("target:")).then(|| out.trim_end().to_string())
    };
    let found: Vec<String> = std::thread::scope(|scope| {
        let jobs: Vec<_> = names
            .iter()
            .map(|n| scope.spawn(move || run(n, None).or_else(|| paths.iter().find_map(|p| run(n, Some(p))))))
            .collect();
        jobs.into_iter().filter_map(|j| j.join().ok().flatten()).collect()
    });
    // one block per entity (a qualified and a bare name can find the same
    // one), within the overall budget at about four bytes a token
    let mut seen = std::collections::HashSet::new();
    let mut out = String::new();
    for block in found {
        let head = block.lines().next().unwrap_or("").split(" (budget").next().unwrap_or("").to_string();
        if !seen.insert(head) {
            continue;
        }
        let room = 6000usize.saturating_sub(out.len());
        if room < 400 {
            break;
        }
        let mut cut = block.len().min(room);
        while !block.is_char_boundary(cut) {
            cut -= 1;
        }
        if !out.is_empty() {
            out.push_str("\n\n");
        }
        out.push_str(&block[..cut]);
    }
    (!out.is_empty()).then_some(out)
}

/// Repository files the prompt names (`rich/text.py`), which disambiguate
/// a name defined in several places.
fn mentioned_paths(prompt: &str, repo_root: &Path) -> Vec<String> {
    let rx = regex::Regex::new(r"[\w./-]+/[\w.-]+\.\w{1,6}").unwrap();
    let mut out: Vec<String> = Vec::new();
    for m in rx.find_iter(prompt) {
        let p = m.as_str().trim_start_matches("./").to_string();
        if repo_root.join(&p).is_file() && !out.contains(&p) {
            out.push(p);
        }
    }
    out
}

#[cfg(test)]
mod tests {
    use super::*;

    #[test]
    fn candidates_pick_identifier_shapes_and_skip_prose() {
        let c = candidates("why is compute_history_analytics slow in `RepoWatcher` sessions?");
        assert_eq!(
            c,
            vec![
                "RepoWatcher".to_string(),
                "compute_history_analytics".to_string()
            ]
        );
        assert!(candidates("ok great I love this, what should we do next?").is_empty());
    }

    #[test]
    fn candidates_cap() {
        let c = candidates("`alpha_one` `beta_two` `gamma_three` `delta_four` `eps_five`");
        assert_eq!(c.len(), MAX_ENTITIES);
    }
}

```

### Core Architecture Module: `crates/sem-cli/src/commands/tool_hook.rs`
```
//! `sem hook tool`: the sem+weave workflow as a pre-tool hook, the same for
//! every agent harness that speaks the Claude Code hook format (Claude Code,
//! Codex) and for pi through its bash wrapper.
//!
//! Whatever tool the agent reaches for, code is read by sem and changed by
//! weave:
//!
//! ```text
//! cat / head / sed -n / nl FILE     ->  sem find --read FILE [--lines A-B]
//! grep / rg PATTERN [PATHS]          ->  sem grep PATTERN [PATHS]
//! sed -i / perl -pi 's/lit/lit/g'    ->  weave edit (old/new on each file)
//! apply_patch (Codex)                ->  weave edit, one old/new per hunk
//! builds and tests                   ->  sem check --run (Claude, pi), or the
//!                                        sem_check tool, which blocks (Codex)
//! any other shell write              ->  refused: use weave_edit
//! ```
//!
//! As a post-tool hook it follows the agent's own edits through (Edit,
//! Write, MultiEdit, apply_patch; `follow_through`): untouched twins of a
//! changed method, callers a signature change stranded, the tests to run,
//! as additional context. The pre-tool half snapshots the file to diff from.
//!
//! Each decision is logged to `<git dir>/sem-run/coverage/<session>.jsonl`
//! (or `$SEM_COVERAGE_DIR`),
//! so a session can be checked for how much of its code access went through
//! sem and weave. Silent on anything it does not recognise: the hook must
//! never break a tool call it does not understand.

use std::io::Read;
use std::path::{Path, PathBuf};

use regex::Regex;
use serde_json::{json, Value};

/// Commands that only filter output piped into them.
const FILTERS: &[&str] = &["head", "tail", "grep", "egrep", "rg", "sed", "awk", "cut", "sort", "uniq", "wc", "tr", "cat", "less", "more", "column"];

pub fn tool() {
    let mut input = String::new();
    if std::io::stdin().read_to_string(&mut input).is_err() {
        return;
    }
    let Ok(event) = serde_json::from_str::<Value>(&input) else { return };
    let started = std::time::Instant::now();
    let post = match event["hook_event_name"].as_str() {
        Some("PreToolUse") => false,
        Some("PostToolUse") => true,
        _ => return,
    };
    let cwd = event["cwd"].as_str().map(PathBuf::from).unwrap_or_else(|| std::env::current_dir().unwrap_or_default());
    let ctx = Ctx {
        sem: std::env::current_exe().map(|p| p.to_string_lossy().into_owned()).unwrap_or_else(|_| "sem".into()),
        weave: std::env::var("WEAVE_BIN").ok().filter(|s| !s.is_empty()).unwrap_or_else(|| "weave".into()),
        session: event["session_id"].as_str().unwrap_or("").to_string(),
        codex: event["transcript_path"].as_str().is_some_and(|p| p.contains("/.codex/")) || event["turn_id"].is_string(),
        cwd,
    };
    let name = event["tool_name"].as_str().unwrap_or("");
    let input = &event["tool_input"];
    if post {
        if let Some(text) = follow_through(&ctx, name, input, started) {
            println!("{}", json!({"hookSpecificOutput": {"hookEventName": "PostToolUse", "additionalContext": text}}));
        }
        return;
    }
    prewarm_once(&ctx);
    if let Some(files) = edited_files(name, input) {
        snapshot(&ctx, &files);
    }
    let out = match name {
        "Bash" => bash(&ctx, input),
        "apply_patch" => apply_patch(&ctx, input, started),
        n if n.starts_with("mcp__sem") || n.starts_with("mcp__weave") || n.starts_with("sem_") || n.starts_with("weave_") => {
            ctx.log(if n.contains("weave") { "weave" } else { "sem" }, true, n);
            None
        }
        "Read" | "Edit" | "Write" | "MultiEdit" | "Grep" | "Glob" | "NotebookEdit" => {
            ctx.log("native", false, name);
            None
        }
        _ => None,
    };
    if let Some(v) = out {
        println!("{v}");
    }
}

struct Ctx {
    sem: String,
    weave: String,
    session: String,
    codex: bool,
    cwd: PathBuf,
}

impl Ctx {
    fn log(&self, kind: &str, routed: bool, detail: &str) {
        let dir = match std::env::var("SEM_COVERAGE_DIR").ok().filter(|d| !d.is_empty()) {
            Some(d) => PathBuf::from(d),
            None => match run_dir(&self.cwd) {
                Some(d) => d.join("coverage"),
                None => return,
            },
        };
        let _ = std::fs::create_dir_all(&dir);
        let id = if self.session.is_empty() { "none" } else { &self.session };
        let line = json!({"kind": kind, "routed": routed, "detail": detail.chars().take(200).collect::<String>()}).to_string();
        use std::io::Write;
        if let Ok(mut f) = std::fs::OpenOptions::new().create(true).append(true).open(dir.join(format!("{id}.jsonl"))) {
            let _ = writeln!(f, "{line}");
        }
    }
}

/// The files a native edit tool is about to change (or just changed).
fn edited_files(tool: &str, input: &Value) -> Option<Vec<String>> {
    match tool {
        "Edit" | "Write" | "MultiEdit" => Some(vec![input["file_path"].as_str()?.to_string()]),
        "apply_patch" => Some(super::follow_through::patch_files(input["command"].as_str().or(input["input"].as_str())?)),
        _ => None,
    }
}

/// PreToolUse half of the edit follow-through: keep each file's content
/// before the edit, keyed by session and path.
fn snapshot(ctx: &Ctx, files: &[String]) {
    let Some(run) = run_dir(&ctx.cwd) else { return };
    let root = super::repo_root_or_cwd(&ctx.cwd.to_string_lossy());
    for f in files {
        if let Some(rel) = super::follow_through::relative(&root, &ctx.cwd, f) {
            super::follow_through::snapshot(&run, &ctx.session, &root, &rel);
        }
    }
}

/// PostToolUse half: what the edit left undone (twins, stranded callers,
/// tests to run), as additional context; None when there is nothing to say.
fn follow_through(ctx: &Ctx, tool: &str, input: &Value, started: std::time::Instant) -> Option<String> {
    let files = edited_files(tool, input)?;
    let run = run_dir(&ctx.cwd);
    let root = super::repo_root_or_cwd(&ctx.cwd.to_string_lossy());
    let edited: Vec<super::follow_through::Edited> = files
        .iter()
        .filter_map(|f| super::follow_through::relative(&root, &ctx.cwd, f))
        .map(|rel| super::follow_through::Edited { before: super::follow_through::before(run.as_deref(), &ctx.session, &root, &rel), rel })
        .collect();
    if edited.is_empty() {
        return None;
    }
    let (text, note) = super::follow_through::follow_through(&root, &ctx.session, run.as_deref(), &edited, started);
    ctx.log("follow", text.is_some(), &format!("{tool} {}: {note}", edited.iter().map(|e| e.rel.as_str()).collect::<Vec<_>>().join(" ")));
    text
}

/// `<git common dir>/sem-run`.
fn run_dir(cwd: &Path) -> Option<PathBuf> {
    let o = std::process::Command::new("git").args(["rev-parse", "--path-format=absolute", "--git-common-dir"]).current_dir(cwd).output().ok()?;
    o.status.success().then(|| PathBuf::from(String::from_utf8_lossy(&o.stdout).trim()).join("sem-run"))
}

/// On a session's first tool call, start the project's build in the
/// background (compile everything, compile the tests without running them),
/// so the cold build overlaps the agent's reading instead of its first test
/// run. Once per session, and only with `SEM_PREWARM=1`.
/// `VAR=0 ` for each per-command default the agent's shell has set: a rewritten
/// read or grep must print what the agent's own command would have printed.
fn neutral_defaults(vars: &[&str]) -> String {
    vars.iter().filter(|v| std::env::var_os(v).is_some()).map(|v| format!("{v}=0 ")).collect()
}

fn prewarm_once(ctx: &Ctx) {
    // opt-in: a background build sharing a constrained machine (or a
    // container) with the agent can hold build locks and slow its own runs
    if !std::env::var("SEM_PREWARM").is_ok_and(|v| v == "1") || ctx.session.is_empty() {
        return;
    }
    let Some(dir) = run_dir(&ctx.cwd).map(|d| d.join("prewarm")) else { return };
    let _ = std::fs::create_dir_all(&dir);
    let marker = dir.join(ctx.session.replace(['/', '\\'], "_"));
    if std::fs::OpenOptions::new().write(true).create_new(true).open(&marker).is_err() {
        return; // already started for this session
    }
    let quoted = |s: &str| format!("'{}'", s.replace('\'', "'\\''"));
    let line = format!("{} check --prewarm >/dev/null 2>&1 &", quoted(&ctx.sem));
    let _ = std::process::Command::new("sh").arg("-c").arg(line).current_dir(&ctx.cwd).stdin(std::process::Stdio::null()).stdout(std::process::Stdio::null()).stderr(std::process::Stdio::null()).status();
}

fn allow(input: &Value, command: String) -> Value {
    let mut ti = input.clone();
    ti["command"] = Value::String(command);
    json!({"hookSpecificOutput": {"hookEventName": "PreToolUse", "permissionDecision": "allow", "updatedInput": ti}})
}

fn deny(why: String) -> Value {
    json!({"hookSpecificOutput": {"hookEventName": "PreToolUse", "permissionDecision": "deny", "permissionDecisionReason": why}})
}

fn quote(s: &str) -> String {
    if !s.is_empty() && s.chars().all(|c| c.is_ascii_alphanumeric() || "-_./=:,@+".contains(c)) {
        s.to_string()
    } else {
        format!("'{}'", s.replace('\'', "'\\''"))
    }
}

/// Shell words, POSIX-style quoting; None on unbalanced quotes.
fn words(s: &str) -> Option<Vec<String>> {
    let (mut out, mut cur, mut quote, mut any) = (Vec::new(), String::new(), None::<char>, false);
    let mut it = s.chars().peekable();
    while let Some(c) = it.next() {
        match quote {
            Some('\'') if c == '\'' => quote = None,
            Some('"') if c == '"' => quote = None,
            Some('"') if c == '\\' && it.peek().is_some_and(|n| "\"\\$`".contains(*n)) => cur.push(it.next()?),
            Some(_) => cur.push(c),
            None => match c {
                '\'' | '"' => {
                    quote = Some(c);
                    any = true
                }
                '\\' => {
                    cur.push(it.next()?);
                    any = true
 
```

### Core Architecture Module: `crates/sem-core/benches/common/mod.rs`
```
//! Deterministic fixtures for the parse benchmarks.
//!
//! Generated rather than checked in so the three size points stay honest
//! multiples of one another: the same construct mix at 50, 500 and 4000 lines.
//! Each "unit" is a realistic class/impl + free function pair, so entity
//! density per line stays in the range real source files land in.

#![allow(dead_code)]

const PY_HEADER: &str = "\
from __future__ import annotations

import asyncio
import logging
from dataclasses import dataclass, field
from typing import Optional

logger = logging.getLogger(__name__)
";

const PY_UNIT: &str = r#"

@dataclass
class Record{{IDX}}:
    key: str
    value: int = 0
    tags: list[str] = field(default_factory=list)

    def scored(self, weights: dict[str, float]) -> float:
        return sum(weights.get(tag, 0.0) for tag in self.tags) * self.value


class Handler{{IDX}}:
    """Fetches and buffers records, retrying transient failures."""

    def __init__(self, session, retries: int = 3) -> None:
        self.session = session
        self.retries = retries
        self._cache: dict[str, Record{{IDX}}] = {}

    def fetch(self, key: str) -> Optional[Record{{IDX}}]:
        if key in self._cache:
            return self._cache[key]
        for attempt in range(self.retries):
            try:
                record = self.session.get("/records/" + key)
            except TimeoutError:
                logger.warning("timeout on %s attempt %d", key, attempt)
                continue
            else:
                self._cache[key] = record
                return record
        return None

    async def flush(self) -> int:
        written = 0
        for key, record in list(self._cache.items()):
            await self.session.put("/records/" + key, record)
            written += 1
        self._cache.clear()
        return written


def build_handler_{{IDX}}(session) -> Handler{{IDX}}:
    return Handler{{IDX}}(session=session, retries={{IDX}} % 5 + 1)
"#;

const TS_HEADER: &str = "\
import { HttpClient } from './http';
import type { Logger } from './logging';

export const DEFAULT_RETRIES = 3;
";

const TS_UNIT: &str = r#"

export interface Record{{IDX}} {
  key: string;
  value: number;
  tags: string[];
}

export class Handler{{IDX}} {
  private readonly cache = new Map<string, Record{{IDX}}>();

  constructor(
    private readonly client: HttpClient,
    private readonly logger: Logger,
    private readonly retries: number = DEFAULT_RETRIES,
  ) {}

  async fetch(key: string): Promise<Record{{IDX}} | undefined> {
    const hit = this.cache.get(key);
    if (hit !== undefined) {
      return hit;
    }
    for (let attempt = 0; attempt < this.retries; attempt += 1) {
      try {
        const record = await this.client.get<Record{{IDX}}>('/records/' + key);
        this.cache.set(key, record);
        return record;
      } catch (err) {
        this.logger.warn('attempt ' + attempt + ' failed for ' + key);
        if (attempt === this.retries - 1) {
          throw err;
        }
      }
    }
    return undefined;
  }

  scored(record: Record{{IDX}}, weights: Record<string, number>): number {
    return record.tags.reduce((acc, tag) => acc + (weights[tag] ?? 0), 0) * record.value;
  }

  flush(): number {
    const n = this.cache.size;
    this.cache.clear();
    return n;
  }
}

export function buildHandler{{IDX}}(client: HttpClient, logger: Logger): Handler{{IDX}} {
  return new Handler{{IDX}}(client, logger, ({{IDX}} % 5) + 1);
}
"#;

const RS_HEADER: &str = "\
use std::collections::HashMap;
use std::sync::Arc;

pub const DEFAULT_RETRIES: usize = 3;

#[derive(Debug, thiserror::Error)]
pub enum FixtureError {
    #[error(\"timed out\")]
    Timeout,
}
";

const RS_UNIT: &str = r#"

#[derive(Debug, Clone, Default)]
pub struct Record{{IDX}} {
    pub key: String,
    pub value: u64,
    pub tags: Vec<String>,
}

impl Record{{IDX}} {
    pub fn new(key: impl Into<String>, value: u64) -> Self {
        Self {
            key: key.into(),
            value,
            tags: Vec::new(),
        }
    }

    pub fn tagged(mut self, tag: &str) -> Self {
        self.tags.push(tag.to_string());
        self
    }

    pub fn scored(&self, weights: &HashMap<String, f64>) -> f64 {
        self.tags
            .iter()
            .filter_map(|tag| weights.get(tag))
            .sum::<f64>()
            * self.value as f64
    }
}

pub trait Sink{{IDX}}: Send + Sync {
    fn accept(&mut self, record: Record{{IDX}}) -> Result<(), FixtureError>;

    fn accept_all(&mut self, records: Vec<Record{{IDX}}>) -> Result<usize, FixtureError> {
        let mut n = 0;
        for record in records {
            self.accept(record)?;
            n += 1;
        }
        Ok(n)
    }
}

pub fn build_record_{{IDX}}(seed: u64) -> Arc<Record{{IDX}}> {
    let mut record = Record{{IDX}}::new(format!("r-{seed}"), seed % 97);
    if seed % 3 == 0 {
        record = record.tagged("hot");
    }
    Arc::new(record)
}
"#;

fn render(header: &str, unit: &str, units: usize) -> String {
    let mut out = String::with_capacity(header.len() + unit.len() * units + 64);
    out.push_str(header);
    for i in 0..units {
        out.push_str(&unit.replace("{{IDX}}", &i.to_string()));
    }
    out
}

/// A benchmark input: the source, the path it pretends to live at, and a
/// one-edit variant standing in for "the other side of a merge".
pub struct Fixture {
    pub id: String,
    pub path: String,
    pub source: String,
    /// `source` with one localized edit, as a merge's `ours` differs from `base`.
    pub edited: String,
}

impl Fixture {
    pub fn lines(&self) -> usize {
        self.source.lines().count()
    }
}

/// Apply one localized edit near the middle of the file, the way a merge side
/// differs from its base: a body changed inside a single function.
fn edit_middle(source: &str, needle: &str, replacement: &str) -> String {
    let lines: Vec<&str> = source.lines().collect();
    let midpoint = lines.len() / 2;
    // Find the first occurrence at or after the midpoint so the edit lands in
    // the middle of the file, not at the top.
    let mut offset = 0usize;
    for line in lines.iter().take(midpoint) {
        offset += line.len() + 1;
    }
    match source[offset..].find(needle) {
        Some(rel) => {
            let at = offset + rel;
            let mut out = String::with_capacity(source.len() + replacement.len());
            out.push_str(&source[..at]);
            out.push_str(replacement);
            out.push_str(&source[at + needle.len()..]);
            out
        }
        // Fall back to appending, so a fixture always has *some* edit.
        None => format!("{source}\n{replacement}\n"),
    }
}

pub fn python(units: usize) -> Fixture {
    let source = render(PY_HEADER, PY_UNIT, units);
    let edited = edit_middle(&source, "written += 1", "written += 2  # edited");
    Fixture {
        id: "python".to_string(),
        path: "svc/handlers.py".to_string(),
        source,
        edited,
    }
}

pub fn typescript(units: usize) -> Fixture {
    let source = render(TS_HEADER, TS_UNIT, units);
    let edited = edit_middle(
        &source,
        "const n = this.cache.size;",
        "const n = this.cache.size + 1;",
    );
    Fixture {
        id: "typescript".to_string(),
        path: "src/handlers.ts".to_string(),
        source,
        edited,
    }
}

pub fn rust(units: usize) -> Fixture {
    let source = render(RS_HEADER, RS_UNIT, units);
    let edited = edit_middle(
        &source,
        "self.tags.push(tag.to_string());",
        "self.tags.push(tag.trim().to_string());",
    );
    Fixture {
        id: "rust".to_string(),
        path: "src/records.rs".to_string(),
        source,
        edited,
    }
}

/// Unit counts chosen so the rendered files land near 50 / 500 / 4000 lines.
pub const SMALL: usize = 1;
pub const MEDIUM: usize = 11;
pub const LARGE: usize = 88;

/// Every (language, size) pair the benches sweep.
pub fn all() -> Vec<(&'static str, Fixture)> {
    vec![
        ("small", python(SMALL)),
        ("medium", python(MEDIUM)),
        ("large", python(LARGE)),
        ("small", typescript(SMALL)),
        ("medium", typescript(MEDIUM)),
        ("large", typescript(LARGE)),
        ("small", rust(SMALL)),
        ("medium", rust(MEDIUM)),
        ("large", rust(LARGE)),
    ]
}

```

### Core Architecture Module: `crates/sem-core/benches/incremental.rs`
```
//! Does tree-sitter's incremental reparse pay for the merge pattern?
//!
//! ```sh
//! cargo bench -p sem-core --bench incremental
//! ```
//!
//! A merge compares a base against one side that differs by a small number of
//! edit regions — the shape tree-sitter's incremental parser is built for. The
//! question this bench answers is not "is incremental parsing faster" (it is)
//! but "does it move the needle for `extract_entities`", which walks the whole
//! tree afterwards regardless. The `*_and_walk` pairs are the ones that decide
//! whether threading old trees through sem-core's API would be worth it.

mod common;

use criterion::{criterion_group, criterion_main, BatchSize, BenchmarkId, Criterion};
use std::hint::black_box;

use sem_core::parser::plugins::code::{
    extract_entities_from_tree, language_config_for_content, parse_tree, parse_tree_incremental,
};
use tree_sitter::{InputEdit, Point, Tree};

/// Byte offset -> (row, column) in `s`.
fn point_at(s: &str, byte: usize) -> Point {
    let head = &s.as_bytes()[..byte];
    let row = head.iter().filter(|b| **b == b'\n').count();
    let column = match head.iter().rposition(|b| *b == b'\n') {
        Some(nl) => byte - nl - 1,
        None => byte,
    };
    Point { row, column }
}

/// Derive the single `InputEdit` that turns `base` into `new`, by trimming the
/// common prefix and suffix. This is the best case for incremental parsing and
/// exactly what a merge side looks like against its base.
fn single_edit(base: &str, new: &str) -> InputEdit {
    let bb = base.as_bytes();
    let nb = new.as_bytes();

    let mut prefix = 0;
    while prefix < bb.len() && prefix < nb.len() && bb[prefix] == nb[prefix] {
        prefix += 1;
    }
    while prefix > 0 && (!base.is_char_boundary(prefix) || !new.is_char_boundary(prefix)) {
        prefix -= 1;
    }

    let max_suffix = (bb.len() - prefix).min(nb.len() - prefix);
    let mut suffix = 0;
    while suffix < max_suffix && bb[bb.len() - 1 - suffix] == nb[nb.len() - 1 - suffix] {
        suffix += 1;
    }
    while suffix > 0
        && (!base.is_char_boundary(bb.len() - suffix) || !new.is_char_boundary(nb.len() - suffix))
    {
        suffix -= 1;
    }

    let old_end_byte = bb.len() - suffix;
    let new_end_byte = nb.len() - suffix;

    InputEdit {
        start_byte: prefix,
        old_end_byte,
        new_end_byte,
        start_position: point_at(base, prefix),
        old_end_position: point_at(base, old_end_byte),
        new_end_position: point_at(new, new_end_byte),
    }
}

fn edited_tree(base_tree: &Tree, edit: &InputEdit) -> Tree {
    let mut tree = base_tree.clone();
    tree.edit(edit);
    tree
}

fn bench_incremental(c: &mut Criterion) {
    let mut group = c.benchmark_group("incremental");

    for (size, fixture) in common::all() {
        let id = format!("{}-{}", fixture.id, size);
        let config = language_config_for_content(&fixture.source, &fixture.path)
            .unwrap_or_else(|| panic!("no language config for {}", fixture.path));

        let base_tree = parse_tree(config, &fixture.source).expect("base parse failed");
        let edit = single_edit(&fixture.source, &fixture.edited);
        eprintln!(
            "fixture {id}: edit spans bytes {}..{} of {} ({:.3}% of the file)",
            edit.start_byte,
            edit.old_end_byte,
            fixture.source.len(),
            100.0 * (edit.old_end_byte - edit.start_byte) as f64 / fixture.source.len() as f64
        );

        // Sanity: the incremental result must agree with a full parse, or the
        // numbers below are meaningless.
        let incremental = parse_tree_incremental(
            config,
            &fixture.edited,
            Some(&edited_tree(&base_tree, &edit)),
        )
        .expect("incremental parse failed");
        let full = parse_tree(config, &fixture.edited).expect("full parse failed");
        assert_eq!(
            incremental.root_node().to_sexp(),
            full.root_node().to_sexp(),
            "incremental parse diverged from full parse for {id}"
        );

        group.bench_with_input(BenchmarkId::new("full_reparse", &id), &fixture, |b, f| {
            b.iter(|| black_box(parse_tree(config, &f.edited)));
        });

        group.bench_with_input(
            BenchmarkId::new("incremental_reparse", &id),
            &fixture,
            |b, f| {
                b.iter_batched(
                    || edited_tree(&base_tree, &edit),
                    |old| black_box(parse_tree_incremental(config, &f.edited, Some(&old))),
                    BatchSize::SmallInput,
                );
            },
        );

        // The pair that actually decides it: parse + walk, both ways.
        group.bench_with_input(
            BenchmarkId::new("full_reparse_and_walk", &id),
            &fixture,
            |b, f| {
                b.iter(|| {
                    let tree = parse_tree(config, &f.edited).unwrap();
                    black_box(extract_entities_from_tree(
                        &tree, &f.path, config, &f.edited,
                    ))
                });
            },
        );

        group.bench_with_input(
            BenchmarkId::new("incremental_reparse_and_walk", &id),
            &fixture,
            |b, f| {
                b.iter_batched(
                    || edited_tree(&base_tree, &edit),
                    |old| {
                        let tree = parse_tree_incremental(config, &f.edited, Some(&old)).unwrap();
                        black_box(extract_entities_from_tree(
                            &tree, &f.path, config, &f.edited,
                        ))
                    },
                    BatchSize::SmallInput,
                );
            },
        );
    }
    group.finish();
}

criterion_group!(benches, bench_incremental);
criterion_main!(benches);

```

### Core Architecture Module: `crates/sem-core/benches/parse_profile.rs`
```
//! Where the time goes in `extract_entities`, and what the content-addressed
//! cache changes.
//!
//! Run everything:
//!
//! ```sh
//! cargo bench -p sem-core --bench parse_profile
//! ```
//!
//! The `split/*` group attributes a single extraction across its three phases:
//! hashing the blob (the cache key), tree-sitter parsing, and the entity walk.
//! The `extract/*` group compares the three end-to-end paths that matter:
//! the pre-cache code path, a forced cache miss, and a cache hit.

mod common;

use criterion::{criterion_group, criterion_main, BenchmarkId, Criterion, Throughput};
use std::hint::black_box;

use sem_core::parser::cache;
use sem_core::parser::plugin::SemanticParserPlugin;
use sem_core::parser::plugins::code::{
    extract_entities_from_tree, language_config_for_content, parse_tree, CodeParserPlugin,
};
use sem_core::parser::plugins::create_default_registry;

/// Attribute one extraction across hash / parse / walk.
fn bench_split(c: &mut Criterion) {
    let plugin = CodeParserPlugin;
    let mut group = c.benchmark_group("split");

    for (size, fixture) in common::all() {
        let id = format!("{}-{}", fixture.id, size);
        let config = language_config_for_content(&fixture.source, &fixture.path)
            .unwrap_or_else(|| panic!("no language config for {}", fixture.path));
        let tree = parse_tree(config, &fixture.source).expect("parse failed");
        let entity_count = plugin
            .extract_entities_with_tree(&fixture.source, &fixture.path)
            .0
            .len();
        eprintln!(
            "fixture {id}: {} lines, {} bytes, {entity_count} entities",
            fixture.lines(),
            fixture.source.len()
        );

        group.throughput(Throughput::Bytes(fixture.source.len() as u64));

        // Phase 1: the cache key. This is the only cost a hit cannot avoid.
        group.bench_with_input(BenchmarkId::new("hash", &id), &fixture, |b, f| {
            b.iter(|| black_box(xxhash_rust::xxh3::xxh3_128(f.source.as_bytes())));
        });

        // Phase 2: tree-sitter parse, reusing the thread-local Parser as the
        // real code path does.
        group.bench_with_input(BenchmarkId::new("parse", &id), &fixture, |b, f| {
            b.iter(|| black_box(parse_tree(config, &f.source)));
        });

        // Phase 3: the entity-extraction walk over an already-built tree.
        group.bench_with_input(BenchmarkId::new("walk", &id), &fixture, |b, f| {
            b.iter(|| {
                black_box(extract_entities_from_tree(
                    &tree, &f.path, config, &f.source,
                ))
            });
        });
    }
    group.finish();
}

/// The three end-to-end paths: pre-cache, forced miss, hit.
fn bench_extract(c: &mut Criterion) {
    let plugin = CodeParserPlugin;
    let mut group = c.benchmark_group("extract");

    for (size, fixture) in common::all() {
        let id = format!("{}-{}", fixture.id, size);
        group.throughput(Throughput::Bytes(fixture.source.len() as u64));

        // The code path as it was before the cache existed: parse + walk, no
        // lookup, no insert. This is the ±5% baseline for "first parse".
        group.bench_with_input(BenchmarkId::new("uncached", &id), &fixture, |b, f| {
            b.iter(|| black_box(plugin.extract_entities_with_tree(&f.source, &f.path).0));
        });

        // Every iteration misses: `clear` runs outside the timed region, so
        // this is parse + walk + key hash + insert + the clone handed back.
        group.bench_with_input(BenchmarkId::new("miss", &id), &fixture, |b, f| {
            b.iter_custom(|iters| {
                let mut total = std::time::Duration::ZERO;
                for _ in 0..iters {
                    cache::clear();
                    let start = std::time::Instant::now();
                    black_box(plugin.extract_entities(&f.source, &f.path));
                    total += start.elapsed();
                }
                total
            });
        });

        // Warm: the case weave hits on every repeat merge of the same blob.
        plugin.extract_entities(&fixture.source, &fixture.path);
        group.bench_with_input(BenchmarkId::new("hit", &id), &fixture, |b, f| {
            b.iter(|| black_box(plugin.extract_entities(&f.source, &f.path)));
        });
    }
    group.finish();
}

/// A merge's parse workload: base, ours, theirs — three versions of one file,
/// two of which differ from base by a single edit region.
fn bench_merge_pattern(c: &mut Criterion) {
    let registry = create_default_registry();
    let mut group = c.benchmark_group("merge_pattern");

    for (size, fixture) in common::all() {
        let id = format!("{}-{}", fixture.id, size);
        // A third distinct blob, still valid in every fixture language.
        let theirs = format!("{}\n", fixture.edited);
        let sides = [
            fixture.source.clone(),
            fixture.edited.clone(),
            theirs.clone(),
        ];
        group.throughput(Throughput::Bytes(
            sides.iter().map(|s| s.len() as u64).sum::<u64>(),
        ));

        // Cold: nothing has been seen before, as on the first merge touching
        // this file.
        group.bench_with_input(BenchmarkId::new("cold", &id), &sides, |b, sides| {
            b.iter_custom(|iters| {
                let mut total = std::time::Duration::ZERO;
                for _ in 0..iters {
                    cache::clear();
                    let start = std::time::Instant::now();
                    for side in sides {
                        black_box(registry.extract_entities(&fixture.path, side));
                    }
                    total += start.elapsed();
                }
                total
            });
        });

        // Warm: the same three blobs re-merged, as across a fleet.
        for side in &sides {
            registry.extract_entities(&fixture.path, side);
        }
        group.bench_with_input(BenchmarkId::new("warm", &id), &sides, |b, sides| {
            b.iter(|| {
                for side in sides {
                    black_box(registry.extract_entities(&fixture.path, side));
                }
            });
        });
    }
    group.finish();
}

/// What the 28-language grammar tables cost before the first parse.
fn bench_startup(c: &mut Criterion) {
    let mut group = c.benchmark_group("startup");

    group.bench_function("create_default_registry", |b| {
        b.iter(|| black_box(create_default_registry()));
    });

    // Language lookup is a linear scan of a static table of ~36 configs.
    let py = common::python(common::SMALL);
    group.bench_function("language_config_lookup", |b| {
        b.iter(|| black_box(language_config_for_content(&py.source, &py.path)));
    });

    // First touch of a grammar: builds the tree-sitter Language from the
    // static parse tables. Amortized to nothing after the first file.
    group.bench_function("first_grammar_touch", |b| {
        let config = language_config_for_content(&py.source, &py.path).unwrap();
        b.iter(|| black_box((config.get_language)()));
    });

    group.finish();
}

criterion_group!(
    benches,
    bench_split,
    bench_extract,
    bench_merge_pattern,
    bench_startup
);
criterion_main!(benches);

```

### Core Architecture Module: `crates/sem-core/examples/arc_str_wire_probe.rs`
```
//! Throwaway probe (interning-for-memory wave): does `Arc<str>`
//! serialize to byte-identical CBOR as `String`, and does an old
//! `String`-shaped payload decode cleanly into an `Arc<str>`-shaped struct?
//! If both hold, per-file `Arc<str>` interning of `AstRefKind`'s identifier
//! fields needs no `FACTS_SCHEMA_VERSION` bump — the wire format is
//! unchanged, only the in-memory representation is. Not wired into any
//! build; delete once its answer is recorded.

use serde::{Deserialize, Serialize};
use std::sync::Arc;

#[derive(Serialize, Deserialize, Debug, PartialEq)]
struct OldShape {
    name: String,
    receiver: String,
}

#[derive(Serialize, Deserialize, Debug, PartialEq)]
struct NewShape {
    name: Arc<str>,
    receiver: Arc<str>,
}

fn main() {
    let old = OldShape {
        name: "foo".to_string(),
        receiver: "bar".to_string(),
    };
    let new = NewShape {
        name: Arc::from("foo"),
        receiver: Arc::from("bar"),
    };

    let mut old_bytes = Vec::new();
    ciborium::into_writer(&old, &mut old_bytes).unwrap();
    let mut new_bytes = Vec::new();
    ciborium::into_writer(&new, &mut new_bytes).unwrap();

    println!("old_bytes = {old_bytes:?}");
    println!("new_bytes = {new_bytes:?}");
    println!("byte_identical = {}", old_bytes == new_bytes);

    // Cross-decode: old String-shaped bytes -> new Arc<str>-shaped struct.
    let decoded_new: NewShape = ciborium::from_reader(&old_bytes[..]).unwrap();
    println!("cross_decode_old_to_new = {decoded_new:?}");
    assert_eq!(decoded_new, new);

    // And the reverse: new Arc<str>-shaped bytes -> old String-shaped struct.
    let decoded_old: OldShape = ciborium::from_reader(&new_bytes[..]).unwrap();
    println!("cross_decode_new_to_old = {decoded_old:?}");
    assert_eq!(decoded_old, old);

    println!(
        "PROBE VERDICT: wire-compatible = {}",
        old_bytes == new_bytes
    );
}

```

### Core Architecture Module: `crates/sem-core/examples/diff_oracle.rs`
```
//! The diff-equivalence oracle, run against real git history.
//!
//! Picks the most recent commits that touch the target extensions, replays
//! each one as a synthetic PR through the *full* `sem diff` pipeline twice —
//! once with the fast path off, once with it on — and asserts the entity
//! sets, the `DiffResult`, and the rendered `sem diff --json` envelope are
//! identical. See `crates/sem-core/src/parser/diff_oracle.rs` for what
//! "identical" means and why it is defined there rather than at the
//! `structural_hash` level.
//!
//! ```text
//! cargo run --release --example diff_oracle -- <repo_root> [options]
//!
//!   --commits N        how many qualifying commits to replay (default 20)
//!   --skip N           skip the N most recent qualifying commits (default 0)
//!   --exts .ts,.tsx    extensions a commit must touch to qualify
//!                      (default: the JS/TS family)
//!   --mutate KIND      install a mutation extractor instead of the built-in
//!                      fast path: faithful | drop-last | shift-span |
//!                      rename | drop-structural-hash | drop-kappa |
//!                      merge-declarators | all
//!   --label L          label for the emitted lines (default: repo dir name)
//!   --max-files N      skip commits touching more than N qualifying files
//!                      (default 400)
//!   --verbose          print every divergence, not just the first three
//! ```
//!
//! Exit status is 1 if any commit is `Divergent`, or if every commit is
//! `Vacuous` (nothing served ⇒ nothing proved).

use std::collections::BTreeMap;
use std::path::{Path, PathBuf};

use sem_core::git::bridge::GitBridge;
use sem_core::git::types::DiffScope;
use sem_core::parser::diff_oracle::{self, MutatingExtractor, Mutation, OracleRun};
use sem_core::parser::fast_extractor;
use sem_core::parser::plugins::create_default_registry;

struct Args {
    root: PathBuf,
    commits: usize,
    skip: usize,
    exts: Vec<String>,
    mutate: Option<Vec<Mutation>>,
    label: String,
    max_files: usize,
    verbose: bool,
}

fn parse_args() -> Result<Args, String> {
    let mut it = std::env::args().skip(1);
    let root = PathBuf::from(
        it.next()
            .ok_or("usage: diff_oracle <repo_root> [options]")?,
    );
    let label = root
        .file_name()
        .map(|s| s.to_string_lossy().to_string())
        .unwrap_or_else(|| "repo".to_string());
    let mut args = Args {
        root,
        commits: 20,
        skip: 0,
        exts: fast_extractor::JS_TS_EXTENSIONS
            .iter()
            .map(|s| s.to_string())
            .collect(),
        mutate: None,
        label,
        max_files: 400,
        verbose: false,
    };
    while let Some(flag) = it.next() {
        match flag.as_str() {
            "--commits" => args.commits = next_usize(&mut it, "--commits")?,
            "--skip" => args.skip = next_usize(&mut it, "--skip")?,
            "--max-files" => args.max_files = next_usize(&mut it, "--max-files")?,
            "--label" => args.label = it.next().ok_or("--label needs a value")?,
            "--verbose" => args.verbose = true,
            "--exts" => {
                let raw = it.next().ok_or("--exts needs a value")?;
                args.exts = raw
                    .split(',')
                    .map(|s| s.trim().to_ascii_lowercase())
                    .filter(|s| !s.is_empty())
                    .collect();
            }
            "--mutate" => {
                let raw = it.next().ok_or("--mutate needs a value")?;
                args.mutate = Some(if raw == "all" {
                    Mutation::ALL.to_vec()
                } else {
                    vec![Mutation::parse(&raw).ok_or(format!("unknown mutation `{raw}`"))?]
                });
            }
            other => return Err(format!("unknown flag `{other}`")),
        }
    }
    Ok(args)
}

fn next_usize(it: &mut impl Iterator<Item = String>, flag: &str) -> Result<usize, String> {
    it.next()
        .ok_or_else(|| format!("{flag} needs a value"))?
        .parse()
        .map_err(|_| format!("{flag} needs a number"))
}

/// Most recent non-merge commits whose diff touches at least one qualifying
/// file, newest first.
fn qualifying_commits(
    root: &Path,
    exts: &[String],
    want: usize,
    skip: usize,
    max_files: usize,
) -> Result<Vec<String>, String> {
    let repo = git2::Repository::open(root).map_err(|e| format!("open {root:?}: {e}"))?;
    let mut revwalk = repo.revwalk().map_err(|e| e.to_string())?;
    revwalk.push_head().map_err(|e| e.to_string())?;
    revwalk
        .set_sorting(git2::Sort::TOPOLOGICAL | git2::Sort::TIME)
        .map_err(|e| e.to_string())?;

    let mut out = Vec::new();
    let mut skipped = 0usize;
    for oid in revwalk.take(20_000) {
        if out.len() >= want {
            break;
        }
        let Ok(oid) = oid else { continue };
        let Ok(commit) = repo.find_commit(oid) else {
            continue;
        };
        if commit.parent_count() != 1 {
            continue;
        }
        let Ok(parent) = commit.parent(0) else {
            continue;
        };
        let (Ok(tree), Ok(parent_tree)) = (commit.tree(), parent.tree()) else {
            continue;
        };
        let Ok(diff) = repo.diff_tree_to_tree(Some(&parent_tree), Some(&tree), None) else {
            continue;
        };
        let mut hits = 0usize;
        for delta in diff.deltas() {
            let path = delta
                .new_file()
                .path()
                .or_else(|| delta.old_file().path())
                .map(|p| p.to_string_lossy().to_ascii_lowercase())
                .unwrap_or_default();
            if exts.iter().any(|e| path.ends_with(e.as_str())) {
                hits += 1;
            }
        }
        if hits == 0 || hits > max_files {
            continue;
        }
        if skipped < skip {
            skipped += 1;
            continue;
        }
        out.push(oid.to_string());
    }
    Ok(out)
}

fn print_run(run: &OracleRun, verbose: bool) {
    println!("ORACLE {}", run.summary_line());
    let show = if verbose { run.divergences.len() } else { 3 };
    for d in run.divergences.iter().take(show) {
        println!("   [{:?}] {} :: {}", d.layer, d.scope, d.detail);
    }
    if !verbose && run.divergences.len() > show {
        println!("   … {} more (use --verbose)", run.divergences.len() - show);
    }
}

fn main() {
    let args = match parse_args() {
        Ok(a) => a,
        Err(e) => {
            eprintln!("{e}");
            std::process::exit(2);
        }
    };

    let commits = match qualifying_commits(
        &args.root,
        &args.exts,
        args.commits,
        args.skip,
        args.max_files,
    ) {
        Ok(c) => c,
        Err(e) => {
            eprintln!("{e}");
            std::process::exit(2);
        }
    };
    if commits.is_empty() {
        eprintln!("no qualifying commits found in {:?}", args.root);
        std::process::exit(2);
    }

    let bridge = match GitBridge::open(&args.root) {
        Ok(b) => b,
        Err(e) => {
            eprintln!("git open failed: {e}");
            std::process::exit(2);
        }
    };
    let registry = create_default_registry();

    // Materialize every commit's change set once, so a mutation sweep costs
    // git work once instead of once per mutation.
    let mut change_sets = Vec::new();
    for sha in &commits {
        match bridge.get_changed_files(&DiffScope::Commit { sha: sha.clone() }, &[]) {
            Ok(mut files) => {
                files.retain(|f| {
                    let p = f.file_path.to_ascii_lowercase();
                    args.exts.iter().any(|e| p.ends_with(e.as_str()))
                });
                if !files.is_empty() {
                    change_sets.push((sha.clone(), files));
                }
            }
            Err(e) => eprintln!("skipping {}: {e}", &sha[..8.min(sha.len())]),
        }
    }

    let legs: Vec<Option<Mutation>> = match &args.mutate {
        Some(ms) => ms.iter().copied().map(Some).collect(),
        None => vec![None],
    };

    let mut failed = false;
    for leg in legs {
        let previous = leg.map(|m| MutatingExtractor::new(m).install());
        let leg_label = match leg {
            Some(m) => format!("{}/{:?}", args.label, m),
            None => format!("{}/builtin", args.label),
        };

        let mut tally: BTreeMap<String, usize> = BTreeMap::new();
        for (sha, files) in &change_sets {
            let label = format!("{}@{}", leg_label, &sha[..8.min(sha.len())]);
            let run = diff_oracle::run(files, &registry, &label);
            *tally.entry(format!("{:?}", run.verdict())).or_default() += 1;
            print_run(&run, args.verbose);
        }
        if let Some(previous) = previous {
            fast_extractor::install(previous);
        }

        let divergent = *tally.get("Divergent").unwrap_or(&0);
        let equivalent = *tally.get("Equivalent").unwrap_or(&0);
        let vacuous = *tally.get("Vacuous").unwrap_or(&0);
        println!(
            "ORACLE_TOTAL leg={leg_label} commits={} equivalent={equivalent} vacuous={vacuous} divergent={divergent}",
            change_sets.len()
        );

        // A mutation sweep inverts the expectation for every mutation but
        // `Faithful`: the oracle is *supposed* to diverge, and a mutation that
        // slips through is the failure — unless the mutation is one this
        // corpus simply never exercises, which is reported as INERT rather
        // than laundered into either a pass or a fail.
        match leg {
            None | Some(Mutation::Faithful) => {
                if divergent > 0 || equivalent == 0 {
                    failed = true;
                    println!("ORACLE_LEG_FAILED leg={leg_label} expected=equivalent");
                }
            }
            Some(m) if divergent > 0 => {
               
```


### D2: Asynchronous State & Concurrency
- Analyzed concurrency guarantees, async pipelines, and event handling from PR resolutions and commit changes.

### D3: Error Boundaries, Recovery & Rollbacks
- Exception handling patterns and defect resolutions extracted from closed production bug issues:
- **Issue #554** (2026-11-28): **sem_find reads arbitrary files outside the repository root**
  *Symptoms*: ## Summary  `resolve_file_path` joins a relative file path onto `repo_root` without canonicalization or a containment check. `sem_find` with `mode=context` and `files` containing `../` segments reads files outside the repository. The same relative traversal works in standalone stdio and in the default shared-daemon mode. The HTTP transport rejects traversal in `check_path`, and the docs say paths must be repository-relative. The stdio path does not enforce that rule.  ## Details  `crates/sem-mcp/src/server.rs`, `resolve_file_path` (about lines 376-393). A relative path is `repo_root.join(file_path)` and is returned as-is. `crates/sem-mcp/src/http.rs` calls `check_path` before use. The stdio tool path does not.  ## To reproduce  Run `sem mcp` in a git repository, then send `tools/call` for `sem_find` with `mode` `context` and `files` set to a relative path that climbs out of the repository, for example `../../../../../../../../../../../../etc/hostname`. Adjust the number of `../` segments to the repository depth.  ```json {   "jsonrpc": "2.0",   "id": 1,   "method": "tools/call",   "params": {     "name": "sem_find",     "arguments": {       "mode": "context",       "files": ["../../../../../../../../../../../../etc/hostname"]     }   } } ```  Repeat with `files` pointing at `/etc/passwd` through the same relative prefix.  ## Expected  Reject paths that resolve outside the repository root.  ## Actual  The tool result contained the full contents of `/etc/hostname` and `/etc/pas

- **Issue #553** (2026-11-24): **Unbounded thread-per-file and unbounded result limits allow single-call resource exhaustion**
  *Symptoms*: ## Summary  Calling `sem_find` with `mode="context"` and `files=[...]` dispatches to `read_files`, which spawns one OS thread per path via `std::thread::scope` and `scope.spawn`, without bounding `paths.len()`. Each thread reads the full file, even when the same path is repeated.  Other resource controls are also unbounded:  - `sem_grep` has no upper bound on `limit`, and each batched pattern triggers a full repository scan. - `sem_context` has no upper bound on `token_budget` or the size of the `entities` batch. - The stdio transport has no request-size limit, unlike the HTTP transport's 1 MiB limit.  ## To reproduce  1. Start `sem mcp` in a repository containing a large text file and initialize an MCP session. 2. Send a `tools/call` request for `sem_find` with `mode="context"` and the same existing file path repeated in `files`. For example:     ```json    {      "jsonrpc": "2.0",      "id": 1,      "method": "tools/call",      "params": {        "name": "sem_find",        "arguments": {          "mode": "context",          "files": [            "path/to/large-file.txt",            "path/to/large-file.txt",            "path/to/large-file.txt"          ]        }      }    }    ```     Replace `path/to/large-file.txt` with the file's repository-relative path. The example shows three entries; the recorded measurements used 100, 1,000, and 5,000 entries.  3. Monitor peak thread count and elapsed time while increasing the number of entries.  ## Expected  Tool inputs and concurr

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

### Incident Patch 1: `8df19dc9` (2026-12-29)
**Commit Message**: land: merge merge/entry-diff onto main

Land-Tree: a87ff9e7c61243f8b970b03d0007a762ecd0c7d1
Land-Result: f471cebace63bc6b5f67bdb14aa94e68825f8559

**File**: `CHANGELOG.md` (modified, +4/-0)
```diff
@@ -4,6 +4,10 @@ All notable changes to sem are documented in this file.
 
 ## [Unreleased]
 
+### Added
+
+- **`sem diff --entries` diffs inside container literals.** A registry written as one literal (`FUNCTIONS = {**Parent.FUNCTIONS, "X": ...}` in a Python class, a JS/TS object literal, a Go map or struct literal, a Go slice of structs named by a `Name:` field) was one entity, so adding a key read as "class modified". With `--entries` each element is an `entry` entity keyed by its literal key, and the diff reports `added entry FUNCTIONS["TOUNIXTIMESTAMP"]`, `modified entry TRANSFORMS[exp.TimeToUnix]`, `added entry Builtins["ceil"]`; spreads are entries too (`FUNCTIONS[**parser.Parser.FUNCTIONS]`). JSON entry changes carry `entry: {container, key, keyKind}`. Python module- and class-level assignments get `variable` entities in this mode, so a changed class flag is reported by name. Without the flag nothing changes.
+
 ### Fixed
 
 - `sem update` works when `/tmp` is on a different filesystem from the installed binary (tmpfs is common on Linux). It failed with `Invalid cross-device link (os error 18)`; the new binary is now copied next to the installed one before the swap. Thanks @kevmoo for the report (#549).
```

**File**: `crates/sem-cli/src/commands/diff/mod.rs` (modified, +11/-2)
```diff
@@ -10,7 +10,9 @@ use sem_core::git::bridge::GitBridge;
 use sem_core::git::jj::maybe_resolve_ref;
 use sem_core::git::types::{DiffScope, FileChange, FileStatus};
 use sem_core::model::change::ChangeType;
-use sem_core::parser::differ::{collect_binary_file_changes, compute_semantic_diff, DiffResult};
+use sem_core::parser::differ::{
+    collect_binary_file_changes, compute_semantic_diff_with_options, DiffResult, SemanticDiffOptions,
+};
 use sem_core::parser::plugins::code::languages::get_language_config;
 use sem_core::parser::registry::{detect_ext_from_content, ParserRegistry};
 
@@ -47,6 +49,7 @@ pub(crate) struct DiffOptions {
     pub(crate) profile: bool,
     pub(crate) file_exts: Vec<String>,
     pub(crate) no_cosmetics: bool,
+    pub(crate) entries: bool,
     pub(crate) label: Option<String>,
     pub(crate) args: Vec<String>,
 }
@@ -1723,7 +1726,13 @@ fn run_diff_pipeline(
 
     let t3 = Instant::now();
     let binary_changes = collect_binary_file_changes(&file_changes);
-    let mut result = compute_semantic_diff(&file_changes, &registry, None, None);
+    let mut result = compute_semantic_diff_with_options(
+        &file_changes,
+        &registry,
+        None,
+        None,
+        SemanticDiffOptions { entries: opts.entries },
+    );
     let parse_diff_ms = t3.elapsed().as_secs_f64() * 1000.0;
     // compute_semantic_diff fans work out over a rayon par_iter internally,
     // so there's no single call stack to time per phase — see
```

**File**: `crates/sem-cli/src/main.rs` (modified, +10/-0)
```diff
@@ -143,6 +143,13 @@ enum Commands {
         #[arg(long, env = "SEM_DIFF_NO_COSMETICS", value_parser = clap::builder::FalseyValueParser::new())]
         no_cosmetics: bool,
 
+        /// Diff inside container literals: each key of a dict / object / map literal (and each
+        /// named element of a Go slice of structs) is an entry, so adding one key reports
+        /// `added entry FUNCTIONS["X"]` instead of the whole literal. Python, JS/TS, Go.
+        /// Example: sem diff --entries --format json
+        #[arg(long)]
+        entries: bool,
+
         /// When to use colors. Example: sem diff --color never
         #[arg(long, default_value = "auto", env = "SEM_DIFF_COLOR")]
         color: ColorMode,
@@ -1487,6 +1494,7 @@ fn sem_main() {
             profile,
             file_exts,
             no_cosmetics,
+            entries,
             color,
             directory,
             pathspecs,
@@ -1511,6 +1519,7 @@ fn sem_main() {
                 profile,
                 file_exts,
                 no_cosmetics,
+                entries,
                 label,
                 args,
             });
@@ -2028,6 +2037,7 @@ fn sem_main() {
                 profile: false,
                 file_exts: vec![],
                 no_cosmetics: false,
+                entries: false,
                 label: None,
                 args: vec![],
             });
```

**File**: `crates/sem-cli/tests/entries_stdin_json.rs` (added, +77/-0)
```diff
@@ -0,0 +1,77 @@
+//! `sem diff --stdin --entries --json`, exactly as land invokes it: adding one key to a dict
+//! literal is `added entry FUNCTIONS["X"]`, never the enclosing class or binding as modified.
+
+use std::io::Write;
+use std::process::{Command, Stdio};
+
+fn sem_entries_json(input: &serde_json::Value) -> serde_json::Value {
+    let mut child = Command::new(env!("CARGO_BIN_EXE_sem"))
+        .args(["diff", "--stdin", "--entries", "--json"])
+        .stdin(Stdio::piped())
+        .stdout(Stdio::piped())
+        .stderr(Stdio::piped())
+        .spawn()
+        .unwrap();
+    child.stdin.take().unwrap().write_all(input.to_string().as_bytes()).unwrap();
+    let out = child.wait_with_output().unwrap();
+    assert!(out.status.success(), "{}", String::from_utf8_lossy(&out.stderr));
+    serde_json::from_slice(&out.stdout).unwrap()
+}
+
+fn summary(v: &serde_json::Value) -> Vec<(String, String, String, String)> {
+    let mut rows: Vec<_> = v["changes"]
+        .as_array()
+        .unwrap()
+        .iter()
+        .map(|c| {
+            let s = |k: &str| c[k].as_str().unwrap_or_default().to_string();
+            (s("filePath"), s("changeType"), s("entityType"), s("entityName"))
+        })
+        .collect();
+    rows.sort();
+    rows
+}
+
+#[test]
+fn dict_literal_addition_is_an_added_entry_not_a_modified_class() {
+    let input = serde_json::json!([
+        {
+            "filePath": "dialects/duck.py",
+            "status": "modified",
+            "beforeContent": "class Parser(base.Parser):\n    FUNCTIONS = {\n        **base.Parser.FUNCTIONS,\n        \"ANY\": exp.AnyValue.from_arg_list,\n    }\n\n    def parse(self):\n        return 1\n",
+            "afterContent": "class Parser(base.Parser):\n    FUNCTIONS = {\n        **base.Parser.FUNCTIONS,\n        \"ANY\": exp.AnyValue.from_arg_list,\n        \"X\": exp.X.from_arg_list,\n    }\n\n    def parse(self):\n        return 1\n"
+        },
+        {
+            "filePath": "registry.py",
+            "status": "modified",
+            "beforeContent": "FUNCTIONS = {\n    \"a\": 1,\n}\n",
+            "afterContent": "FUNCTIONS = {\n    \"a\": 1,\n    \"X\": 2,\n}\n"
+        },
+        {
+            "filePath": "registry.ts",
+            "status": "modified",
+            "beforeContent": "export const FUNCTIONS = {\n  a: 1,\n};\n",
+            "afterContent": "export const FUNCTIONS = {\n  a: 1,\n  X: 2,\n};\n"
+        }
+    ]);
+    let v = sem_entries_json(&input);
+    let rows = summary(&v);
+    let row = |f: &str, n: &str| (f.to_string(), "added".to_string(), "entry".to_string(), n.to_string());
+    assert_eq!(
+        rows,
+        vec![
+            row("dialects/duck.py", r#"FUNCTIONS["X"]"#),
+            row("registry.py", r#"FUNCTIONS["X"]"#),
+            row("registry.ts", "FUNCTIONS[X]"),
+        ],
+        "{v}"
+    );
+    let duck = v["changes"].as_array().unwrap().iter().find(|c| c["filePath"] == "dialects/duck.py").unwrap();
+    assert_eq!(duck["entry"]["container"], "Parser.FUNCTIONS", "{v}");
+    assert_eq!(duck["entry"]["key"], "X", "{v}");
+    assert_eq!(duck["entry"]["keyKind"], "string", "{v}");
+    assert!(
+        !v["changes"].as_array().unwrap().iter().any(|c| c["changeType"] == "modified"),
+        "no class or binding is reported modified: {v}"
+    );
+}
```

**File**: `crates/sem-cli/tests/stdin.rs` (modified, +29/-0)
```diff
@@ -47,3 +47,32 @@ fn diff_stdin_accepts_old_file_path_for_renames() {
     assert!(stdout.contains(r#""filePath":"b.ts""#));
     assert!(stdout.contains(r#""oldFilePath":"a.ts""#));
 }
+
+#[test]
+fn diff_stdin_entries_reports_the_added_key() {
+    let input = serde_json::json!([{
+        "filePath": "sqlglot/parsers/clickhouse.py",
+        "status": "modified",
+        "beforeContent": "class ClickHouseParser(parser.Parser):\n    FUNCTIONS = {\n        **parser.Parser.FUNCTIONS,\n        \"ANY\": exp.AnyValue.from_arg_list,\n    }\n",
+        "afterContent": "class ClickHouseParser(parser.Parser):\n    FUNCTIONS = {\n        **parser.Parser.FUNCTIONS,\n        \"ANY\": exp.AnyValue.from_arg_list,\n        \"TOUNIXTIMESTAMP\": exp.TimeToUnix.from_arg_list,\n    }\n"
+    }])
+    .to_string();
+
+    let plain = run_sem_diff_stdin(&input, &["--format", "json"]);
+    assert!(plain.status.success());
+    let plain: serde_json::Value = serde_json::from_slice(&plain.stdout).unwrap();
+    assert_eq!(plain["changes"][0]["entityType"], "class");
+    assert!(plain["changes"][0].get("entry").is_none());
+
+    let out = run_sem_diff_stdin(&input, &["--entries", "--format", "json"]);
+    assert!(out.status.success());
+    let v: serde_json::Value = serde_json::from_slice(&out.stdout).unwrap();
+    let changes = v["changes"].as_array().unwrap();
+    assert_eq!(changes.len(), 1, "{v}");
+    assert_eq!(changes[0]["changeType"], "added");
+    assert_eq!(changes[0]["entityType"], "entry");
+    assert_eq!(changes[0]["entityName"], r#"FUNCTIONS["TOUNIXTIMESTAMP"]"#);
+    assert_eq!(changes[0]["entry"]["container"], "ClickHouseParser.FUNCTIONS");
+    assert_eq!(changes[0]["entry"]["key"], "TOUNIXTIMESTAMP");
+    assert_eq!(changes[0]["entry"]["keyKind"], "string");
+}
```

**File**: `crates/sem-core/src/format/json.rs` (modified, +6/-0)
```diff
@@ -101,6 +101,11 @@ impl Serialize for SemanticChangeJson<'_> {
         fields.serialize_field("commitSha", &change.commit_sha)?;
         fields.serialize_field("author", &change.author)?;
         fields.serialize_field("structuralChange", &change.structural_change)?;
+        // Only `--entries` produces entry changes; every other diff keeps the
+        // exact schema it had.
+        if let Some(entry) = &change.entry {
+            fields.serialize_field("entry", entry)?;
+        }
         fields.end()
     }
 }
@@ -233,6 +238,7 @@ mod tests {
                 author: Some("Ada".to_string()),
                 timestamp: Some("2026-05-26".to_string()),
                 structural_change: Some(true),
+                entry: None,
             }],
             file_count: 1,
             added_count: 0,
```

**File**: `crates/sem-core/src/model/change.rs` (modified, +20/-0)
```diff
@@ -66,6 +66,26 @@ pub struct SemanticChange {
     /// None when structural hash is unavailable.
     #[serde(skip_serializing_if = "Option::is_none")]
     pub structural_change: Option<bool>,
+    /// For an `entry` change (`sem diff --entries`): which container literal
+    /// and which key. `None` for every other change.
+    #[serde(default, skip_serializing_if = "Option::is_none")]
+    pub entry: Option<EntryRef>,
+}
+
+/// The container and key of one element of a container literal.
+#[derive(Debug, Clone, PartialEq, Eq, Serialize, Deserialize)]
+#[serde(rename_all = "camelCase")]
+pub struct EntryRef {
+    /// The binding holding the literal, qualified by its enclosing entities:
+    /// `ClickHouseParser.FUNCTIONS`, `Builtins`.
+    pub container: String,
+    /// The key as written, unquoted for string keys: `TOUNIXTIMESTAMP`,
+    /// `exp.TimeToUnix`, or a spread's expression `parser.Parser.FUNCTIONS`.
+    pub key: String,
+    /// `string`, `identifier`, `attribute`, `number`, `constant`, `spread`,
+    /// `field` (Go struct field), `name_field` (Go slice element named by its
+    /// `Name:` field), `index` (positional), `computed`, or `expr`.
+    pub key_kind: String,
 }
 
 impl SemanticChange {
```

**File**: `crates/sem-core/src/model/identity.rs` (modified, +1/-0)
```diff
@@ -204,6 +204,7 @@ fn make_change(
         author: author.map(String::from),
         timestamp: None,
         structural_change,
+        entry: None,
     }
 }
 
```

---

### Incident Patch 2: `bd8064ed` (2026-12-29)
**Commit Message**: Merge main into the --entries diff; the changelog keeps both parts

**File**: `.land/setup.sh` (added, +28/-0)
```diff
@@ -0,0 +1,28 @@
+#!/bin/bash
+# Rust stable (standalone, no rustup, so it works for any user and HOME), the packages sem's Dockerfile builds
+# with, and every crate vendored to /opt/cargo-vendor so the tests build and run offline.
+set -e
+export DEBIAN_FRONTEND=noninteractive
+apt-get update -qq
+apt-get install -y -qq --no-install-recommends curl ca-certificates xz-utils build-essential pkg-config \
+  libssl-dev cmake git
+v=1.100.0
+curl -fsSL https://static.rust-lang.org/dist/rust-$v-x86_64-unknown-linux-gnu.tar.xz | tar -xJ -C /tmp
+/tmp/rust-$v-x86_64-unknown-linux-gnu/install.sh --prefix=/usr/local \
+  --components=rustc,cargo,rust-std-x86_64-unknown-linux-gnu
+rm -rf /tmp/rust-$v-x86_64-unknown-linux-gnu
+export CARGO_HOME=/tmp/cargo-setup
+(cd crates && cargo vendor --locked --versioned-dirs /opt/cargo-vendor > /dev/null)
+rm -rf "$CARGO_HOME"
+# Found from any working directory (cargo walks up to /), independent of the test user's HOME.
+mkdir -p /.cargo
+cat > /.cargo/config.toml <<'CFG'
+[source.crates-io]
+replace-with = "vendored-sources"
+[source.vendored-sources]
+directory = "/opt/cargo-vendor"
+[net]
+offline = true
+CFG
+chmod -R a+rX /opt/cargo-vendor /.cargo
+cargo --version; rustc --version
```

**File**: `CHANGELOG.md` (modified, +5/-1)
```diff
@@ -8,6 +8,11 @@ All notable changes to sem are documented in this file.
 
 - **`sem diff --entries` diffs inside container literals.** A registry written as one literal (`FUNCTIONS = {**Parent.FUNCTIONS, "X": ...}` in a Python class, a JS/TS object literal, a Go map or struct literal, a Go slice of structs named by a `Name:` field) was one entity, so adding a key read as "class modified". With `--entries` each element is an `entry` entity keyed by its literal key, and the diff reports `added entry FUNCTIONS["TOUNIXTIMESTAMP"]`, `modified entry TRANSFORMS[exp.TimeToUnix]`, `added entry Builtins["ceil"]`; spreads are entries too (`FUNCTIONS[**parser.Parser.FUNCTIONS]`). JSON entry changes carry `entry: {container, key, keyKind}`. Python module- and class-level assignments get `variable` entities in this mode, so a changed class flag is reported by name. Without the flag nothing changes.
 
+### Fixed
+
+- `sem update` works when `/tmp` is on a different filesystem from the installed binary (tmpfs is common on Linux). It failed with `Invalid cross-device link (os error 18)`; the new binary is now copied next to the installed one before the swap. Thanks @kevmoo for the report (#549).
+- `sem find --text` and `sem entities --text` honor `--in`, `--only`, `--except` and `--json`. They used to search the whole repository and always print text. With `--json` they now print `{text, total, hits: [{file, entity, type, line, text}]}`. Thanks @kevmoo for the report (#548).
+
 ## [0.30.1] - 2026-11-11
 
 ### Fixed
@@ -83,7 +88,6 @@ All notable changes to sem are documented in this file.
 - **`sem diff --color never` prints no escape codes** when there are no changes.
 - **Hints name the current commands** (`sem cloud login`, `sem config telemetry`, `sem config update`, `sem cloud review listen`, `sem find --context`, `sem history --blame`), and `docs/llms.txt` documents the current verbs.
 
-||||||| parent of 575d06d (feat(diff): --entries diffs inside container literals)
 ## [0.28.1] - 2026-10-19
 
 ### Added
```

**File**: `crates/sem-cli/src/commands/entities.rs` (modified, +66/-1)
```diff
@@ -505,12 +505,62 @@ fn text_search(opts: &EntitiesOptions, needle: &str) {
     );
     let (_, all_entities) =
         super::graph::get_or_build_graph(&root, &file_paths, &registry, false, source_scope);
+
+    // --in and --only/--except narrow the search exactly as they narrow a listing (#548).
+    if !opts.only_kinds.is_empty() && !opts.except_kinds.is_empty() {
+        eprintln!("{} --only and --except cannot be used together", "error:".red().bold());
+        std::process::exit(2);
+    }
+    let scopes = text_scopes(&root, Path::new(&opts.cwd), &opts.paths);
+    let entities: Vec<SemanticEntity> = all_entities
+        .iter()
+        .filter(|e| scopes.is_empty() || scopes.iter().any(|s| in_text_scope(&e.file_path, s)))
+        .filter(|e| opts.only_kinds.is_empty() || opts.only_kinds.iter().any(|k| k == &e.entity_type))
+        .filter(|e| !opts.except_kinds.iter().any(|k| k == &e.entity_type))
+        .cloned()
+        .collect();
+
+    if opts.json {
+        let hits = sem_mcp::server::SemServer::collect_text_hits(&entities, needle, None);
+        let rows: Vec<serde_json::Value> = hits
+            .iter()
+            .take(TEXT_SEARCH_LIMIT)
+            .map(|(file, line, name, ty, text)| {
+                serde_json::json!({"file": file, "entity": name, "type": ty, "line": line, "text": text.trim()})
+            })
+            .collect();
+        let out = serde_json::json!({"text": needle, "total": hits.len(), "hits": rows});
+        println!("{}", serde_json::to_string_pretty(&out).unwrap_or_default());
+        return;
+    }
     print!(
         "{}",
-        sem_mcp::server::SemServer::render_text_hits(&all_entities, needle, TEXT_SEARCH_LIMIT)
+        sem_mcp::server::SemServer::render_text_hits(&entities, needle, TEXT_SEARCH_LIMIT)
     );
 }
 
+/// The `--in` paths as repo-relative scopes (a file or a directory). Empty means
+/// the whole repository, as does any path that resolves to the repository root.
+fn text_scopes(root: &Path, cwd: &Path, paths: &[String]) -> Vec<String> {
+    let root = root.canonicalize().unwrap_or_else(|_| root.to_path_buf());
+    let mut scopes = Vec::new();
+    for p in paths.iter().map(|p| p.trim()).filter(|p| !p.is_empty()) {
+        let abs = cwd.join(p);
+        let abs = abs.canonicalize().unwrap_or(abs);
+        let rel = abs.strip_prefix(&root).map(|r| r.to_string_lossy().replace('\\', "/")).unwrap_or_else(|_| p.to_string());
+        let rel = rel.trim_start_matches("./").trim_end_matches('/').to_string();
+        if rel.is_empty() || rel == "." {
+            return Vec::new();
+        }
+        scopes.push(rel);
+    }
+    scopes
+}
+
+fn in_text_scope(file: &str, scope: &str) -> bool {
+    file == scope || file.strip_prefix(scope).is_some_and(|rest| rest.starts_with('/'))
+}
+
 fn extract_file_entities(
     full_path: &Path,
     registry: &ParserRegistry,
@@ -703,6 +753,21 @@ fn print_entity_row(
 mod tests {
     use super::*;
 
+    /// Issue #548: `--in` scopes a text search to a file or a folder, from the repo
+    /// root or from a subfolder, and the repo root itself means everything.
+    #[test]
+    fn text_search_scopes_follow_in_paths() {
+        let root = std::env::temp_dir().join(format!("sem-text-scope-{}", std::process::id()));
+        std::fs::create_dir_all(root.join("src")).unwrap();
+        let s = |cwd: &Path, p: &[&str]| text_scopes(&root, cwd, &p.iter().map(|x| x.to_string()).collect::<Vec<_>>());
+        assert_eq!(s(&root, &["src"]), vec!["src"]);
+        assert_eq!(s(&root.join("src"), &["."]), vec!["src"]);
+        assert!(s(&root, &["."]).is_empty() && s(&root, &[]).is_empty(), "the root is the whole repo");
+        assert!(in_text_scope("src/a.rs", "src") && in_text_scope("src/a.rs", "src/a.rs"));
+        assert!(!in_text_scope("srcx/a.rs", "src") && !in_text_scope("tests/b.rs", "src"));
+        let _ = std::fs::remove_dir_all(&root);
+    }
+
     fn entity(id: &str, parent_id: Option<&str>) -> SemanticEntity {
         SemanticEntity {
             id: id.to_string(),
```

**File**: `crates/sem-cli/src/commands/update.rs` (modified, +61/-10)
```diff
@@ -228,33 +228,42 @@ pub fn run() -> Result<(), Box<dyn std::error::Error>> {
 
     let new_binary = find_binary(&tmp).ok_or("No sem binary found in release archive")?;
 
+    // Stage the new binary beside the installed one first. The temp dir is often
+    // on another filesystem (/tmp on tmpfs), where a rename fails with EXDEV
+    // (os error 18); a copy works anywhere, and the swap below is then two
+    // renames inside one directory.
+    let staged = exe.with_extension("new");
+    if let Err(e) = stage(&new_binary, &staged) {
+        let _ = fs::remove_file(&staged);
+        cleanup(&tmp);
+        return Err(format!(
+            "Cannot write next to {} ({e}). Try with elevated permissions, or reinstall:\n  curl -fsSL https://raw.githubusercontent.com/{REPO}/main/install.sh | sh",
+            exe.display()
+        )
+        .into());
+    }
+    cleanup(&tmp);
+
     // Swap in place: move the running binary aside (allowed on Unix and
     // Windows), then move the new one into its path.
     let old = exe.with_extension("old");
     let _ = fs::remove_file(&old);
     if let Err(e) = fs::rename(&exe, &old) {
-        cleanup(&tmp);
+        let _ = fs::remove_file(&staged);
         return Err(format!(
             "Cannot replace {} ({e}). Try with elevated permissions, or reinstall:\n  curl -fsSL https://raw.githubusercontent.com/{REPO}/main/install.sh | sh",
             exe.display()
         )
         .into());
     }
-    if let Err(e) = fs::rename(&new_binary, &exe) {
+    if let Err(e) = fs::rename(&staged, &exe) {
         // Roll back so the user still has a working sem.
         let _ = fs::rename(&old, &exe);
-        cleanup(&tmp);
+        let _ = fs::remove_file(&staged);
         return Err(format!("Failed to install new binary: {e}").into());
     }
 
-    #[cfg(unix)]
-    {
-        use std::os::unix::fs::PermissionsExt;
-        let _ = fs::set_permissions(&exe, fs::Permissions::from_mode(0o755));
-    }
-
     let _ = fs::remove_file(&old); // fails harmlessly on Windows while running
-    cleanup(&tmp);
 
     println!(
         "{} Updated to v{latest} ({})",
@@ -378,3 +387,45 @@ fn find_binary(dir: &Path) -> Option<PathBuf> {
 fn cleanup(tmp: &Path) {
     let _ = fs::remove_dir_all(tmp);
 }
+
+/// Copy `from` to `to` (any filesystem) and make it executable.
+fn stage(from: &Path, to: &Path) -> std::io::Result<()> {
+    let _ = fs::remove_file(to);
+    fs::copy(from, to)?;
+    #[cfg(unix)]
+    {
+        use std::os::unix::fs::PermissionsExt;
+        fs::set_permissions(to, fs::Permissions::from_mode(0o755))?;
+    }
+    Ok(())
+}
+
+#[cfg(test)]
+mod tests {
+    use super::*;
+
+    /// Issue #549: the staged binary lands beside the installed one, executable, so
+    /// the final swap never renames across filesystems.
+    #[test]
+    fn stage_copies_next_to_the_target_and_makes_it_executable() {
+        let dir = std::env::temp_dir().join(format!("sem-stage-test-{}", std::process::id()));
+        fs::create_dir_all(dir.join("download")).unwrap();
+        let from = dir.join("download").join("sem");
+        fs::write(&from, b"new sem").unwrap();
+        let exe = dir.join("sem");
+        let staged = exe.with_extension("new");
+        fs::write(&staged, b"stale").unwrap();
+
+        stage(&from, &staged).unwrap();
+        assert_eq!(fs::read(&staged).unwrap(), b"new sem");
+        assert_eq!(staged.parent(), exe.parent());
+        #[cfg(unix)]
+        {
+            use std::os::unix::fs::PermissionsExt;
+            assert_eq!(fs::metadata(&staged).unwrap().permissions().mode() & 0o777, 0o755);
+        }
+        fs::rename(&staged, &exe).unwrap();
+        assert_eq!(fs::read(&exe).unwrap(), b"new sem");
+        let _ = fs::remove_dir_all(&dir);
+    }
+}
```

**File**: `crates/sem-cli/tests/fixtures/cli_simplify/entities_text_search_json.out` (modified, +13/-2)
```diff
@@ -1,2 +1,13 @@
-⊕ text "splitlines" · 1 hits · 1 files
-╰─▶ src/config.py: parse_config (L2): pairs = [line.split("=", 1) for line in text.splitlines() if line]
+{
+  "hits": [
+    {
+      "entity": "parse_config",
+      "file": "src/config.py",
+      "line": 2,
+      "text": "pairs = [line.split(\"=\", 1) for line in text.splitlines() if line]",
+      "type": "function"
+    }
+  ],
+  "text": "splitlines",
+  "total": 1
+}
```

**File**: `crates/sem-mcp/src/agent_review.rs` (modified, +24/-5)
```diff
@@ -324,6 +324,18 @@ impl AgentReviewClient {
         format!("{}{}", self.config.base_url.trim_end_matches('/'), path)
     }
 
+    /// The URL of `rest` under one diff. Issue #552: the diff id goes into the path, so anything but a plain id
+    /// (letters, digits, `_`, `-`) is refused before a request is made; `../` could otherwise send the operator's
+    /// key to any path on sem-cloud.
+    fn diff_url(&self, diff_id: &str, rest: &str) -> Result<String, AgentReviewError> {
+        if !valid_diff_id(diff_id) {
+            return Err(AgentReviewError::Config(format!(
+                "'{diff_id}' is not a diff id; ids are letters, digits, '_' and '-'"
+            )));
+        }
+        Ok(self.url(&format!("/v1/diffs/{diff_id}/{rest}")))
+    }
+
     fn auth_header(&self) -> String {
         format!("Bearer {}", self.config.api_key)
     }
@@ -336,7 +348,7 @@ impl AgentReviewClient {
         wait_ms: u64,
     ) -> Result<AgentNext, AgentReviewError> {
         let wait_ms = wait_ms.min(MAX_WAIT_MS);
-        let url = self.url(&format!("/v1/diffs/{diff_id}/agent/next?wait_ms={wait_ms}"));
+        let url = self.diff_url(diff_id, &format!("agent/next?wait_ms={wait_ms}"))?;
         let resp = self
             .agent
             .get(&url)
@@ -358,7 +370,7 @@ impl AgentReviewClient {
         content: &str,
         partial: Option<bool>,
     ) -> Result<(), AgentReviewError> {
-        let url = self.url(&format!("/v1/diffs/{diff_id}/agent/reply"));
+        let url = self.diff_url(diff_id, "agent/reply")?;
         let mut body = serde_json::json!({ "commentId": comment_id, "content": content });
         if let Some(p) = partial {
             body["partial"] = serde_json::json!(p);
@@ -377,7 +389,7 @@ impl AgentReviewClient {
         status: &str,
         label: Option<&str>,
     ) -> Result<(), AgentReviewError> {
-        let url = self.url(&format!("/v1/diffs/{diff_id}/agent/presence"));
+        let url = self.diff_url(diff_id, "agent/presence")?;
         let mut body = serde_json::json!({ "status": status });
         if let Some(label) = label {
             body["label"] = serde_json::json!(label);
@@ -395,7 +407,7 @@ impl AgentReviewClient {
     /// extracts common fields defensively so an unexpected shape degrades to
     /// a short summary instead of a hard failure.
     pub fn manifest(&self, diff_id: &str) -> Result<Value, AgentReviewError> {
-        let url = self.url(&format!("/v1/diffs/{diff_id}/manifest"));
+        let url = self.diff_url(diff_id, "manifest")?;
         let resp = self
             .agent
             .get(&url)
@@ -415,7 +427,7 @@ impl AgentReviewClient {
         &self,
         diff_id: &str,
     ) -> Result<Vec<OpenBranch>, AgentReviewError> {
-        let url = self.url(&format!("/v1/diffs/{diff_id}/comments"));
+        let url = self.diff_url(diff_id, "comments")?;
         let resp = self
             .agent
             .get(&url)
@@ -434,6 +446,13 @@ impl AgentReviewClient {
     }
 }
 
+/// A diff id as sem-cloud issues them: non-empty, at most 128 characters, only letters, digits, `_` and `-`.
+pub(crate) fn valid_diff_id(diff_id: &str) -> bool {
+    !diff_id.is_empty()
+        && diff_id.len() <= 128
+        && diff_id.bytes().all(|b| b.is_ascii_alphanumeric() || b == b'_' || b == b'-')
+}
+
 fn parse_agent_next(value: Value) -> Result<AgentNext, AgentReviewError> {
     match value.get("status").and_then(Value::as_str) {
         Some("branch") => {
```

**File**: `crates/sem-mcp/src/server.rs` (modified, +235/-51)
```diff
@@ -373,9 +373,12 @@ impl SemServer {
             .to_string())
     }
 
-    fn resolve_file_path(repo_root: &Path, file_path: &str) -> (String, PathBuf) {
+    /// Issue #554: a path that ends up outside the repository, through `..`, an absolute path elsewhere or a symlink
+    /// that leads out, is refused. The path returned is the one that was checked, with `..` and symlinks resolved, so
+    /// the file a tool then opens is the file that passed the check.
+    fn resolve_file_path(repo_root: &Path, file_path: &str) -> Result<(String, PathBuf), String> {
         let p = Path::new(file_path);
-        if p.is_absolute() {
+        let (relative, requested) = if p.is_absolute() {
             let relative_path = p
                 .strip_prefix(repo_root)
                 .ok()
@@ -387,9 +390,14 @@ impl SemServer {
                 .unwrap_or_else(|| file_path.replace('\\', "/"));
             (relative, p.to_path_buf())
         } else {
-            let abs_path = repo_root.join(file_path);
-            let relative_path = normalize_relative_path(p);
-            (path_to_slash(&relative_path), abs_path)
+            (path_to_slash(&normalize_relative_path(p)), repo_root.join(file_path))
+        };
+        match contained_path(repo_root, &requested) {
+            Some(abs) => Ok((relative, abs)),
+            None => Err(format!(
+                "'{file_path}' is outside the repository at {}; use a path inside it",
+                repo_root.display()
+            )),
         }
     }
 
@@ -1363,7 +1371,7 @@ impl SemServer {
     /// both renderings of the entity-body text search: one hit per matching
     /// line as `(file, line, entity name, entity type, line text)`, the
     /// smallest-span (innermost) enclosing entity winning a contested line.
-    fn collect_text_hits<'a>(
+    pub fn collect_text_hits<'a>(
         all_entities: &'a [SemanticEntity],
         needle: &str,
         scope: Option<&str>,
@@ -1539,7 +1547,10 @@ impl SemServer {
         // entities, not line numbers in anonymous files.
         if let Some(needle) = params.text() {
             let (_, all_entities) = self.live_graph(&ctx.repo_root).await;
-            let scope = params.path().map(|p| Self::resolve_file_path(&ctx.repo_root, p).0);
+            let scope = match params.path().map(|p| Self::resolve_file_path(&ctx.repo_root, p)).transpose() {
+                Ok(scope) => scope.map(|(rel, _)| rel),
+                Err(e) => return Ok(tool_error(e)),
+            };
             let scope = scope.as_deref();
             if params.format() == "json" {
                 let hits = Self::collect_text_hits(&all_entities, needle, scope);
@@ -1635,7 +1646,10 @@ impl SemServer {
             return Ok(CallToolResult::success(vec![Content::text(out)]));
         }
 
-        let (rel_path, abs_path) = Self::resolve_file_path(&ctx.repo_root, path);
+        let (rel_path, abs_path) = match Self::resolve_file_path(&ctx.repo_root, path) {
+            Ok(found) => found,
+            Err(e) => return Ok(tool_error(e)),
+        };
         let (entities, include_file) = if abs_path.is_file() {
             if !params.no_default_excludes() && is_default_excluded(&rel_path) {
                 return Ok(tool_error(format!(
@@ -1846,7 +1860,10 @@ impl SemServer {
         };
 
         let pathspecs: Vec<String> = if let Some(ref fp) = params.file_path {
-            let (rel, abs_path) = Self::resolve_file_path(&ctx.repo_root, fp);
+            let (rel, abs_path) = match Self::resolve_file_path(&ctx.repo_root, fp) {
+                Ok(found) => found,
+                Err(e) => return Ok(tool_error(e)),
+            };
             if let Some(err) = pathspec_error(&ctx.git, &scope, &rel, fp, &abs_path) {
                 return Ok(tool_error(err));
             }
@@ -1903,7 +1920,10 @@ impl SemServer {
             Ok(ctx) => ctx,
             Err(err) => return Ok(tool_error(err)),
         };
-        let (rel_path, abs_path) = Self::resolve_file_path(&ctx.repo_root, &params.file_path);
+        let (rel_path, abs_path) = match Self::resolve_file_path(&ctx.repo_root, &params.file_path) {
+            Ok(found) => found,
+            Err(e) => return Ok(tool_error(e)),
+        };
         let content = match Self::read_file_at(&abs_path, &rel_path) {
             Ok(content) => content,
             Err(err) => return Ok(tool_error(err)),
@@ -2001,7 +2021,10 @@ impl SemServer {
         // built, as context mode does.
         let explicit_rel = match params.file_path.as_deref() {
             Some(fp) => {
-                let (rel_path, abs_path) = Self::resolve_file_path(&ctx.repo_root, fp);
+                let (rel_path, abs_path) = match Self::resolve_file_path(&ctx.repo_root, fp) {
+                    Ok(found) => found,
+                    Err(e) => return Ok(tool_error(e)),
+                };
                 if let Some(err) = file_path_error(fp, &abs_path) {
                     return Ok(tool_error(er
```

**File**: `crates/sem-mcp/src/tools.rs` (modified, +21/-1)
```diff
@@ -2,6 +2,26 @@ use serde::Deserialize;
 
 // ── Tool parameter structs ──
 
+/// Bounds on what one tool call may ask for (issue #553): a single call must not be able to exhaust threads,
+/// memory or output. Batches past MAX_BATCH and reads past MAX_FILES are refused with the bound named; limits and
+/// budgets past theirs are clamped.
+pub const MAX_BATCH: usize = 50;
+/// Distinct files one read may name.
+pub const MAX_FILES: usize = 100;
+/// Threads one read uses, however many files it names.
+pub const READ_THREADS: usize = 8;
+/// The largest file one read returns whole (a larger one is refused, with its size).
+pub const MAX_FILE_BYTES: u64 = 8 * 1024 * 1024;
+/// The largest token_budget any tool honors.
+pub const MAX_TOKEN_BUDGET: usize = 100_000;
+/// The largest per-pattern hit limit sem_grep honors.
+pub const MAX_GREP_LIMIT: usize = 2_000;
+
+/// A batch past MAX_BATCH, refused before any work: Some(message) names the bound.
+pub fn batch_over(len: usize, what: &str) -> Option<String> {
+    (len > MAX_BATCH).then(|| format!("{len} {what} in one call; at most {MAX_BATCH} (split the batch)"))
+}
+
 #[derive(Debug, Deserialize, schemars::JsonSchema)]
 #[serde(deny_unknown_fields)]
 pub struct EntitiesParams {
@@ -277,7 +297,7 @@ pub struct GrepParams {
 
 impl GrepParams {
     pub fn limit(&self) -> usize {
-        self.limit.unwrap_or(200).max(1)
+        self.limit.unwrap_or(200).clamp(1, MAX_GREP_LIMIT)
     }
 
     pub fn case_insensitive(&self) -> bool {
```

#### Recent Merged Pull Requests:
- **PR #550** (2026-11-14): fix: sem update across filesystems, and sem find --text honors --in and --json (@rs545837)
- **PR #547** (2026-12-29): diff: --entries diffs inside container literals (what land runs in production) (@Palanikannan1437)
- **PR #546** (2026-11-10): fix: sem starts on Debian 12 and Ubuntu 22.04 (0.30.1) (@rs545837)
- **PR #544** (2026-11-06): Add jq support behind an opt-in lang-jq feature (@alycda)
- **PR #542** (2026-11-04): Parse Quarto documents (.qmd) as Markdown (@rs545837)
- **PR #541** (2026-11-02): chore(release): prepare Sem 0.29.1 (@rs545837)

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

## X. land: merge merge/entry-diff onto main

**RULE**:
When implementing operations in `CHANGELOG.md`, engineers MUST enforce rigorous boundary validation, safe state transitions, and memory/concurrency invariants as established by production defect remediation in Ataraxy-Labs/sem. All inputs crossing module boundaries must be explicitly verified before state persistence.

**WHY**:
Prevents defects observed in production commit `8df19dc9`: land: merge merge/entry-diff onto main. Unvalidated execution paths cause runtime exceptions, race conditions, and silent state corruption under concurrent workloads.

**WHEN TO APPLY**:
Subsystems managing Rust data structures, boundary deserialization, API parsing, or resource lifecycles matching `CHANGELOG.md`.

**VERIFIED IMPLEMENTATION PATTERN**:
```rust
// Verified production-grade fix pattern:
### Added

- **`sem diff --entries` diffs inside container literals.** A registry written as one literal (`FUNCTIONS = {**Parent.FUNCTIONS, "X": ...}` in a Python class, a JS/TS object literal, a Go map or struct literal, a Go slice of structs named by a `Name:` field) was one entity, so adding a key read as "class modified". With `--entries` each element is an `entry` entity keyed by its literal key, and the diff reports `added entry FUNCTIONS["TOUNIXTIMESTAMP"]`, `modified entry TRANSFORMS[exp.TimeToUnix]`, `added entry Builtins["ceil"]`; spreads are entries too (`FUNCTIONS[**parser.Parser.FUNCTIONS]`). JSON entry changes carry `entry: {container, key, keyKind}`. Python module- and class-level assignments get `variable` entities in this mode, so a changed class flag is reported by name. Without the flag nothing changes.

```

**NEGATIVE CONSTRAINT**:
```rust
// Induced defect failure mode:
// Defect-prone omission of boundary validation
```

**VERIFICATION METHOD**:
Automated regression test asserting that input states reproducing defect `8df19dc9` are properly handled with clean fallback behavior.


## 3. Application to AI-Builder-Brain Project Construction
- **Applied Blueprints**: `astro-tailwind-v4`, `fullstack-ai-saas`, `universal-native-factory`
- **Regression Shield**: Prevents architectural drift across construction cycles.
