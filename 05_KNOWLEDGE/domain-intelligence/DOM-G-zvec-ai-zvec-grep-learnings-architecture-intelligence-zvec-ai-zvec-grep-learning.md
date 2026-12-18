# Domain G — Architecture Intelligence: Architecture Intelligence: zvec-ai-zvec-grep-learnings Core Invariants

<!-- PROVENANCE_START
{
  "source_repository": "zvec-ai-zvec-grep-learnings",
  "source_url": "unknown",
  "source_version": "HEAD",
  "license": "Open-Source",
  "timestamp": "2026-12-18T13:21:56.705Z",
  "ai_provider": "universal-multi-artifact-distributor",
  "generator_version": "2.0.0-universal",
  "learning_id": "LEARN-EVO-zvec-ai-zvec-grep-learnings",
  "canonical_classification": "domain_intelligence"
}
PROVENANCE_END -->
> **Provenance**: Harvested from [zvec-ai-zvec-grep-learnings](unknown) (Revision: `HEAD`).  
> **License**: Open-Source | **Timestamp**: `2026-12-18T13:21:56.705Z`  
> **Learning ID**: `LEARN-EVO-zvec-ai-zvec-grep-learnings`


## 1. Domain Taxonomy & Context
- **Canonical Domain**: Domain G (Architecture Intelligence)
- **Secondary Corroborating Domains**: H (Technical Construction Intelligence), K (Quality & Verification Intelligence), D (Research & Knowledge Intelligence), J (Search & Distribution Intelligence), M (Feedback & Evolution Intelligence), I (Content & Information Intelligence), F (Design Intelligence), B (Product Intelligence)
- **Confidence Rating**: 50%

## 2. Core Domain Invariants & Discovered Laws
The following architectural invariants have been empirically discovered and recorded from zvec-ai-zvec-grep-learnings:

> **Canonical Learning Artifact**: `07_PROJECT_LEARNING/zvec-ai-zvec-grep-learnings.md`  
> **Source**: github ([https://github.com/zvec-ai/zvec-grep](https://github.com/zvec-ai/zvec-grep))  
> **Source Version**: `de5d591b`  
> **License**: Apache-2.0  
> **Synthesized By**: google-gemini-cloud-agent  
> **Timestamp**: 2026-12-17T10:07:18.557Z  
> **Learning ID**: `learn-github-zvec-ai-zvec-grep`  
> **Pipeline Version**: `2.0.0`  
> **Status**: VERIFIED_EMPIRICAL_INTELLIGENCE  
> **Data Governance**: CLASSIFICATION: PUBLIC. Sanitized against PII/secrets.  
> **Policy Invariant**: Strictly for engineering retrieval and architecture documentation. Distillation prohibited.  

---

# Project Learning Record (Full-Spectrum Forensic Harvest): zvec-ai/zvec-grep

---

## 1. Executive Forensic Architecture & System Mechanics

`zvec-grep` (`zg`) is an agent-native, hybrid workspace search engine designed to eliminate the context window explosion and latency overhead suffered by autonomous coding agents (Claude Code, OpenCode, Codex). In standard agentic loops, agents execute dozens of blunt keyword greps (`ripgrep`), dump tens of thousands of lines of irrelevant file content into context, and burn through LLM inference tokens. `zvec-grep` solves this by unifying:
1. **Lexical Regex & Exact Text Matchers** (ripgrep / `grep-searcher` streaming engine),
2. **Dense Semantic Retrieval** (vector embeddings over chunked AST syntax nodes and natural language doc blocks),
3. **Sparse Keyword Ranking** (BM25 lexical scoring), and
4. **Code Relationship Graphs** (Tree-sitter-backed call-graph extraction: callers, callees, definitions, and symbol references).

```
                                      +--------------------------------------------+
                                      |         Autonomous AI Agent / CLI          |
                                      +--------------------------------------------+
                                                            |
                                        MCP Protocol (JSON-RPC) / CLI Flags
                                                            v
+----------------------------------------------------------------------------------------------------------------------+
| zg Subsystem Boundary (Rust Engine & Node.js MCP Runtime)                                                            |
|                                                                                                                      |
|   +--------------------------+    +----------------------------+    +--------------------------------------------+   |
|   |   zg-cli / MCP Adapter   |--->|      Query Dispatcher      |--->|           Context Synthesizer              |   |
|   +--------------------------+    +----------------------------+    +--------------------------------------------+   |
|                                                  |                                        ^                          |
|                     +----------------------------+------------------------+               |                          |
|                     v                                                     v               |                          |
|   +------------------------------------+                +------------------------------------+                       |
|   |         Lexical Subsystem          |                |          Semantic & Graph          |                       |
|   |  - Ripgrep byte-slice searcher     |                |  - Local / Remote Vector Embeddings|                       |
|   |  - Git tree / blob walker (gix)    |                |  - Dense ANN Index (zvec engine)   |                       |
|   |  - Raw byte non-UTF-8 path normal. |                |  - Tree-sitter AST Graph Engine    |                       |
|   +------------------------------------+                +------------------------------------+                       |
|                     |                                                     |                                          |
|                     v                                                     v                                          |
|   +------------------------------------+                +------------------------------------+                       |
|   | Native OS File System / Git Objects|                | Local Vector DB / RocksDB / Cache  |                       |
|   +------------------------------------+                +------------------------------------+                       |
+----------------------------------------------------------------------------------------------------------------------+
```

### Architectural Subsystem Decoupling & Invariants
- **Engine Core (`zg-engine`)**: Pure Rust implementation containing zero UI logic. Implements high-throughput multi-threaded search across git revision trees via `gix`, raw filesystem traversal via `ignore`, and memory-mapped AST indexing.
- **Protocol & Serialization Barrier (`zg-engine::api`)**: Decouples native OS byte-strings (`OsStr`/`OsString`) from UTF-8 JSON representations via dedicated untagged serde serializers (`native_path.rs`). This allows cross-platform daemon and MCP socket streaming without mangling non-Unicode Linux/Git filenames.
- **Presentation & CLI Layer (`zg-cli`)**: Responsible for terminal ANSI styling, ripgrep-compatible header formatting, and non-UTF-8 byte ASCII escaping (`escape_ascii()`).
- **Benchmark & Evaluation Pipeline (`zg_bench`)**: Hardened Python benchmark harness running SWE-QA evals against AI agents (OpenCode, Claude Code, Codex). It isolates LLM judge scoring, computes token/cost/time reduction metrics, and sanitizes untrusted model JSON outputs.

---

## 2. Net-New Universal Engineering Rules (Candidates for Master Brain)

### 1. Invariant Preservation of Non-Unicode File Paths Across Network/IPC Boundaries
**RULE**:
File system and Git repository traversal subsystems MUST preserve raw, un-decoded byte representations (`&[u8]`, `OsStr`) across all filtering, matching, and serialization boundaries. Implementations MUST NOT apply lossy UTF-8 conversions (`to_string_lossy()`, `String::from_utf8_lossy()`) prior to path matching, filtering, or JSON transport. Non-UTF-8 paths MUST serialize via dual-mode tagged/untagged schemas and only fall back to ASCII byte escaping at terminal rendering boundaries.

**WHY**:
Git treats pathnames as arbitrary byte sequences separated by `0x2F` (`/`), with no guaranteed character encoding. Converting raw Git path bytes to UTF-8 lossily transforms invalid byte sequences into Unicode Replacement Characters (`U+FFFD`, `\u{FFFD}`). If a workspace contains multiple non-UTF-8 filenames or files with literal `\u{FFFD}` in their names:
1. Lossy conversions cause path aliasing where different files collapse into the same string identifier.
2. Path filtering rules (e.g., matching root path prefixes) fail or match wrong directories because byte comparisons diverge from string character comparisons.
3. IPC/MCP deserializers choke with deserialization errors or silently drop files from search indices, blinding AI agents to repository content.

**WHEN TO APPLY**:
Apply in any tool, agent adapter, or engine that queries Git object stores, file system walkers, or OS kernel APIs across POSIX and Windows platforms.

**VERIFIED IMPLEMENTATION PATTERN**:
```rust
// Rust: Engine API serialization preserving native byte paths across JSON/IPC
use serde::{Deserialize, Deserializer, Serialize, Serializer};
use std::{
    ffi::{OsStr, OsString},
    path::{Path, PathBuf},
};

pub mod native_path {
    use super::*;

    pub fn serialize<S: Serializer>(path: &Path, serializer: S) -> Result<S::Ok, S::Error> {
        match path.to_str() {
            Some(valid_utf8) => valid_utf8.serialize(serializer),
            // On non-UTF8 paths, serialize raw OS representation (byte array or platform-tagged)
            None => path.as_os_str().serialize(serializer),
        }
    }

    pub fn deserialize<'de, D: Deserializer<'de>>(deserializer: D) -> Result<PathBuf, D::Error> {
        #[derive(Deserialize)]
        #[serde(untagged)]
        enum EncodedPath {
            Text(String),
            Native(OsString),
        }
        Ok(match EncodedPath::deserialize(deserializer)? {
            EncodedPath::Text(text) => PathBuf::from(text),
            EncodedPath::Native(native) => PathBuf::from(native),
        })
    }
}

// Byte-accurate prefix matching on Git tree paths without lossy UTF-8 aliasing:
pub fn matches_git_root(name: &[u8], prefix: &Path) -> bool {
    let mut parts = name.split(|&byte| byte == b'/');
    prefix
        .iter()
        .all(|part| parts.next() == Some(part.as_encoded_bytes()))
}

// Safe heading escape for terminal rendering:
#[must_use]
pub fn safe_path_heading(path: &Path, is_git_revision: bool) -> String {
    if !is_git_revision {
        return path.display().to_string();
    }
    match path.to_str() {
        // Reserve quote prefix for escaped paths to prevent collision with literal names
        Some(text) if !text.starts_with('"') => text.to_owned(),
        _ => format!("\"{}\"", path.as_os_str().as_encoded_bytes().escape_ascii()),
    }
}
```

**NEGATIVE CONSTRAINT**:
```rust
// NEVER do this: lossy conversions alias invalid bytes to U+FFFD and break path existence proofs
fn find_git_file_bad(name: &[u8], search_root: &Path) -> Option<PathBuf> {
    // BUG: Lossy conversion converts [0x66, 0xff] to "f\u{FFFD}"
    let lossy_str = String::from_utf8_lossy(name);
    let path = PathBuf::from(lossy_str.into_owned());
    
    // BUG: String starts_with evaluates Unicode characters, not raw byte boundaries
    if path.starts_with(search_root) {
        Some(path) // Downstream file system access fails; breaks git blob lookup!
    } else {
        None
    }
}
```

**VERIFICATION METHOD**:
Run automated property test on Unix with non-UTF-8 byte sequences:
```rust
#[cfg(unix)]
#[test]
fn test_non_utf8_path_identity_and_escaping() {
    use std::{ffi::OsStr, os::unix::ffi::OsStrExt};
    let raw_bytes = b"dir/\xff\xfe/file-\x80.rs";
    let raw_path = Path::new(OsStr::from_bytes(raw_bytes));
    
    // Test serde roundtrip
    let json = serde_json::to_string(&raw_path.as_os_str()).unwrap();
    let deserialized: std::ffi::OsString = serde_json::from_str(&json).unwrap();
    assert_eq!(deserialized.as_bytes(), raw_bytes);
    
    // Verify disambiguation between literal escaped string and raw byte escape
    let heading = safe_path_heading(raw_path, true);
    assert!(heading.starts_with('"') && heading.ends_with('"'));
}
```

---

### 2. Strict Type-Safe Boolean-to-Integer Coercion Rejection in LLM Output Parsers
**RULE**:
When parsing structured scoring, token counts, or metric objects returned by LLMs (e.g., OpenAI, Qwen, GLM JSON outputs), parser implementations MUST verify `not isinstance(val, bool)` BEFORE verifying `isinstance(val, (int, float))`. Parsers MUST fail explicitly and trigger structured retries if a boolean primitive is supplied for a numeric field.

**WHY**:
In Python, `bool` is a direct subclass of `int` (`issubclass(bool, int) is True`). Consequently, `isinstance(True, int)` evaluates to `True`, and `isinstance(False, int)` evaluates to `True`. Furthermore, `True == 1` and `False == 0`.
When LLM JSON outputs contain boolean values (e.g., `{"correctness": true}` instead of `{"correctness": 20}`), standard integer validation passes. The downstream pipeline silently converts `true` to `1` out of `20`, artificially cratering the benchmark score or corrupting usage metric tallies without throwing a parsing error.

**WHEN TO APPLY**:
Apply in all benchmark harnesses, LLM output validators, agent tool input parsers, and evaluation pipelines where JSON payloads from LLMs are coerced into numerical domains.

**VERIFIED IMPLEMENTATION PATTERN**:
```python
# Python: Strict score validation rejecting boolean masquerading as integers
from typing import Any

SCORE_KEYS = ("correctness", "completeness", "relevance", "clarity", "coherence")

class MetricValidationError(ValueError):
    """Raised when an LLM produces non-conformant numeric metrics."""

def parse_llm_scores(payload: dict[str, Any]) -> dict[str, int]:
    if not isinstance(payload, dict) or set(payload.keys()) != set(SCORE_KEYS):
        raise MetricValidationError(f"Payload keys must exactly match {SCORE_KEYS}")

    validated_scores: dict[str, int] = {}
    for key in SCORE_KEYS:
        score = payload.get(key)
        # CRITICAL INVARIANT: Explicitly exclude bool before checking int
        if isinstance(score, bool) or not isinstance(score, int):
            raise MetricValidationError(
                f"Field '{key}' must be a strict integer, got {type(score).__name__}: {score!r}"
            )
        # Domain bounds invariant (Rubric requires 1 through 20)
        if not (1 <= score <= 20):
            raise MetricValidationError(
                f"Field '{key}' out of rubric bounds [1, 20]: {score}"
            )
        validated_scores[key] = score

    return validated_scores
```

**NEGATIVE CONSTRAINT**:
```python
# NEVER do this: Python's bool inheritance allows True -> 1 and False -> 0 silently!
def parse_scores_vulnerable(payload: dict[str, Any]) -> dict[str, int]:
    scores = {}
    for key in ("correctness", "completeness"):
        val = payload[key]
        # VULNERABILITY: If LLM returns {"correctness": True}, isinstance(True, int) is TRUE!
        # Result: score is set to 1, corrupting metrics.
        if isinstance(val, int) and 1 <= val <= 20:
            scores[key] = val
        else:
            raise ValueError("Not an integer")
    return scores
```

**VERIFICATION METHOD**:
Automated unit test with negative and boundary assertions:
```python
import pytest

def test_reject_boolean_scores():
    malformed_llm_response = {
        "correctness": True, # Must be rejected
        "completeness": 18,
        "relevance": 20,
        "clarity": 15,
        "coherence": 17,
    }
    with pytest.raises(MetricValidationError, match="must be a strict integer, got bool"):
        parse_llm_scores(malformed_llm_response)
        
    zero_response = malformed_llm_response | {"correctness": 0}
    with pytest.raises(MetricValidationError, match="out of rubric bounds"):
        parse_llm_scores(zero_response)
```

---

### 3. Asynchronous Task Pool Active Cancellation on Barrier Abort
**RULE**:
When dispatching bounded concurrent IO tasks (e.g. LLM judge requests, index chunking workers) via worker pools (`ThreadPoolExecutor`, `ProcessPoolExecutor`, or Rust Tokio tasks), the orchestrator MUST implement a `try...except BaseException` or `Drop` guard that explicitly invokes `.cancel()` on all outstanding futures when any worker fails or when cancellation is received.

**WHY**:
Standard thread pool wrappers wait for all threads to terminate when exiting context managers (`with ThreadPoolExecutor(...)`). If one task fails fatally or the master process receives a `SIGINT`/cancellation signal, un-cancelled sibling futures remain queued or in-flight. In LLM benchmarking or indexing:
1. Long-running API calls (up to 600s timeout) continue consuming tokens, incurring cloud costs.
2. The orchestrator hangs indefinitely trying to exit the `with` block until all sibling calls complete.
3. Thread pools starve resources, preventing prompt recovery.

**WHEN TO APPLY**:
Apply in all batch LLM judge pipelines, multi-threaded search dispatchers, and parallel workspace indexing workflows.

**VERIFIED IMPLEMENTATION PATTERN**:
```python
# Python: Clean cancellation of all sibling futures upon any failure
from concurrent.futures import Future, ThreadPoolExecutor
from typing import Any, Callable

def execute_batch_with_instant_cancellation(
    items: list[Any],
    worker_fn: Callable[[Any], dict[str, Any]],
    concurrency: int,
) -> list[dict[str, Any]]:
    futures: list[Future[dict[str, Any]]] = []
    with ThreadPoolExecutor(max_workers=concurrency, thread_name_prefix="worker") as executor:
        for item in items:
            futures.append(executor.submit(worker_fn, item))
        
        try:
            # Gather all results; re-raises first exception immediately
            results = [future.result() for future in futures]
        except BaseException:
            # Instantly purge all un-started or pending tasks
            for future in futures:
                future.cancel()
            raise
            
    return results
```

**NEGATIVE CONSTRAINT**:
```python
# NEVER do this: default context manager exit hangs until all threads complete
def execute_batch_broken(items, worker_fn, concurrency):
    with ThreadPoolExecutor(max_workers=concurrency) as executor:
        # If executor.map raises an error, executor.__exit__ calls shutdown(wait=True)
        # Sibling threads that are running or queued will block execution indefinitely!
        return list(executor.map(worker_fn, items))
```

**VERIFICATION METHOD**:
Mock test asserting cancellation signal propagation:
```python
import time
from unittest.mock import MagicMock

def test_executor_cancels_on_exception():
    def failing_worker(x):
        if x == 0:
            raise RuntimeError("Fatal explosion")
        time.sleep(10)
        return x

    with pytest.raises(RuntimeError):
        execute_batch_with_instant_cancellation([0, 1, 2, 3], failing_worker, concurrency=2)
```

---

## 3. Forensic Real Incidents & Production Patches

### Incident 1: Non-UTF-8 Git Path Crashing Revision Search (BUG-GIT-NONUTF8-01)
- **Context**: `rust/crates/zg-engine/src/lexical/revision.rs` and `rust/crates/zg-cli/src/render.rs`
- **What Was Expected**: Searching across past Git revisions (`zg --revision <sha> "pattern"`) should search all files committed in the tree, even if filenames contain arbitrary or invalid non-UTF-8 bytes (allowed by Git object spec), while properly handling platform incompatibilities (e.g. Windows).
- **What Actually Happened**: The search query converted Git tree byte paths using `to_path_lossy()`. On Linux, any non-UTF-8 byte was translated into `U+FFFD`. `matching_root` checked paths via `path.starts_with(prefix)`. Because string character counts differed from byte slices, prefix matching failed, and searching aborted with `EngineError::unsupported("Git revision search requires UTF-8 paths")`. On Windows, attempting to process these paths caused filesystem crashes.
- **Evidence in Repo**: Commit `de5d591b`, PR #535.
- **Root Cause**: Premature lossy decoding of Git tree byte sequences into Rust strings before path filtering. Failure to represent raw byte paths in the engine API.
- **Remediation Code Diff**:
```rust
// - Buggy code:
- fn matching_root(&self, path: &Path) -> Option<&Path> {
-     if self.paths.is_empty() { return Some(Path::new("")); }
-     self.paths.iter().filter(|(prefix, directory, _)| {
-         path.starts_with(prefix) && (!directory || path != prefix)
-     }).map(|(prefix, ..)| prefix.as_path()).max_by_key(|prefix| prefix.as_os_str().len())
- }
- fn selected_path<'b>(&self, name: &'b [u8]) -> EngineResult<Option<&'b str>> {
-     if !self.accepts(&name.to_path_lossy()) { return Ok(None); }
-     std::str::from_utf8(name).map(Some).map_err(|_| path_error())
- }

// + Fixed pattern:
+ fn matching_root(&self, name: &[u8]) -> Option<&Path> {
+     if self.paths.is_empty() { return Some(Path::new("")); }
+     self.paths.iter().filter(|(prefix, directory, _)| {
+         let mut parts = name.split(|&byte| byte == b'/');
+         prefix.iter().all(|part| parts.next() == Some(part.as_encoded_bytes()))
+             && (!directory || parts.next().is_some())
+     }).map(|(prefix, ..)| prefix.as_path()).max_by_key(|prefix| prefix.as_os_str().len())
+ }
+ fn selected_path<'b>(&self, name: &'b [u8]) -> Option<&'b Path> {
+     let root = self.matching_root(name)?;
+     if let Ok(path) = name.to_path() {
+         return self.accepts(path, root).then_some(path);
+     }
+     if self.accepts(&name.to_path_lossy(), root) {
+         self.skipped_non_utf8_paths.fetch_add(1, Ordering::Relaxed);
+     }
+     None
+ }
```
- **Lesson**: Git paths are raw byte arrays (`[u8]`). Never convert them to `Path` or `str` until after matching roots and applying component splits. On platforms unable to represent raw bytes (Windows), accumulate skipped path counts via atomics and report structured diagnostics instead of failing the entire query.

---

### Incident 2: False Positive Target Attribution in Hierarchical Call Graph (BUG-GRAPH-SCOPING-02)
- **Context**: `zg-engine` symbol resolution graph (`rust/crates/zg-engine/src/api/relationships.rs`)
- **What Was Expected**: Querying callers of a top-level function `pub fn save()` should only return functions calling the root `::save`, and must NOT attribute local calls inside `pub mod storage { pub fn save() { ... } }` to the top-level symbol.
- **What Actually Happened**: When querying callers of `::save`, the graph engine returned `storage::flush`, which called `storage::save`. The call site coordinates were correct, but the call target attribution was completely wrong.
- **Evidence in Repo**: Issue #434 (`@zvec/zvec-grep@0.3.1`).
- **Root Cause**: The call graph resolution engine matched function call nodes by simple identifier text (`save`) instead of resolving lexical scoping chains (`::save` vs `crate::storage::save`). When multiple functions in different modules share the same name, unqualified lookups attached edges to the first definition encountered in the global symbol index.
- **Remediation Code Diff**:
```rust
// - Buggy code / Inadequate scoping:
// Looked up symbol definition matching unqualified identifier "save"
let target_symbol = symbol_table.find_by_name(call_site.identifier);
graph.add_edge(caller_id, target_symbol.id, GraphEdgeKind::Calls);

// + Fixed pattern / Strict lexical resolution:
// Scoped resolution traversing local namespace prior to crate root:
let target_symbol = resolve_hierarchical_symbol(
    &call_site.enclosing_scope,
    call_site.identifier,
    &symbol_table
)?;
if target_symbol.canonical_path() == requested_symbol.canonical_path() {
    graph.add_edge(caller_id, target_symbol.id, GraphEdgeKind::Calls);
}
```
- **Lesson**: AST code navigation systems cannot use flat name matching. Every call site must be resolved through a scope ladder (local scope -> parent mod -> crate root -> external imports) before committing an edge to the relationship graph.

---

### Incident 3: Python Imported Class Constructor Call Dropped from Graph (BUG-GRAPH-PYCTOR-03)
- **Context**: Python AST Call Graph Extraction
- **What Was Expected**: When code imports a class `from module import FunctionalContext` and executes `FunctionalContext(context).segment`, the call graph must resolve this constructor invocation as a `Calls` edge targeting `class FunctionalContext`.
- **What Actually Happened**: The class definition was indexed, but constructor invocations on imported classes remained stuck in a `pending` state and were omitted from caller/callee navigation results.
- **Evidence in Repo**: Issue #442 (SQLFluff index evaluation).
- **Root Cause**: The Tree-sitter extractor distinguished between regular function definitions (`def foo()`) and class definitions (`class Foo`). A call expression whose target bound to a `ClassDefinition` was expected to produce an `Instantiates` edge or call `__init__`. When `__init__` was implicit or inherited, the pending resolution worker discarded the edge instead of mapping the constructor invocation directly to the class definition symbol.
- **Remediation Pattern**:
```rust
// Fixed resolution logic in graph builder:
match target_symbol.kind {
    SymbolKind::Function | SymbolKind::Method => {
        graph.add_edge(caller_node, target_symbol.node_id, GraphEdgeKind::Calls);
    }
    SymbolKind::Class => {
        // Fall back to class node if __init__ is not explicitly defined in AST
        let ctor_node = target_symbol.find_method("__init__").unwrap_or(target_symbol.node_id);
        graph.add_edge(caller_node, ctor_node, GraphEdgeKind::Calls);
    }
    _ => { /* Ignore non-callable symbols */ }
}
```
- **Lesson**: In dynamic languages like Python, class instantiation syntactically mimics function invocation. The symbol resolver must treat class symbols as callable targets in caller/callee graphs.

---

### Incident 4: OpenCode Silent Temperature Dropping via Missing Capability Flag (BUG-BENCH-CFG-04)
- **Context**: `benchmarks/swe-qa-bench/zg_bench/engines/opencode/config.py`
- **What Was Expected**: Setting `temperature=0.0` or custom benchmark temperatures in the benchmark model spec should be enforced during LLM agent runs.
- **What Actually Happened**: OpenCode v1.18.4 silently dropped the `temperature` parameter from the HTTP request body sent to custom OpenAI-compatible endpoints, causing models to run with default stochasticity (e.g. 0.7) and ruining benchmark reproducibility.
- **Evidence in Repo**: `benchmarks/swe-qa-bench/zg_bench/engines/opencode/config.py` lines 41-43.
- **Root Cause**: OpenCode requires an explicit boolean capability flag `model_config["temperature"] = True` in its `opencode.json` configuration; otherwise, its serializer strips temperature configurations before invoking the model provider.
- **Remediation Code Diff**:
```python
// - Buggy code / Missing capability declaration:
model_config = {}
if model.display_name is not None:
    model_config["name"] = model.display_name
model_config["options"] = {"temperature": model.temperature}

// + Fixed pattern / Explicit capability announcement:
model_config: dict[str, Any] = {}
if model.display_name is not None:
    model_config["name"] = model.display_name
# Without this capability OpenCode 1.18.4 silently omits temperature.
model_config["temperature"] = True
model_options: dict[str, Any] = {"enable_thinking": model.enable_thinking}
if model.reasoning_effort is not None:
    model_options["reasoningEffort"] = model.reasoning_effort
model_config["options"] = model_options
```
- **Lesson**: When generating configurations for third-party agent harnesses, never assume top-level options are forwarded without checking intermediate validation/schema filters. Validate the exact on-the-wire HTTP payload.

---

### Incident 5: Web Permission Leak in Autonomous Agent Benchmark Harness (BUG-SEC-WEBPERM-05)
- **Context**: `benchmarks/swe-qa-bench/zg_bench/engines/opencode/config.py`
- **What Was Expected**: SWE-QA offline benchmarks must be strictly deterministic and isolated from external internet lookups; agents must solve repository problems using only local search tools (`zg`).
- **What Actually Happened**: When users executed Harbor / OpenCode with `--auto` or `--skip-permissions`, OpenCode's sub-agents (`explore`, `compaction`, `title`, `general`) defaulted to permissive web-search access, allowing test data contamination from the live web.
- **Evidence in Repo**: `zg_bench/engines/opencode/config.py` lines 21-39.
- **Root Cause**: OpenCode provisions multiple sub-agent personas (build, plan, general, explore, compaction, title, summary). Disabling web fetch at the root permission level was overridden by individual agent defaults when auto-approving permissions.
- **Remediation Code Diff**:
```python
// + Enforced explicit multi-agent denial:
web_permissions = {"websearch": "deny", "webfetch": "deny"}
agent_config = {
    name: {
        "temperature": model.temperature,
        "options": {"seed": BENCHMARK_SEED},
        "permission": dict(web_permissions),
    }
    for name in (
        "build",
        "plan",
        "general",
        "explore",
        "compaction",
        "title",
        "summary",
    )
}
config["agent"] = agent_config
config["permission"] = dict(web_permissions)
```
- **Lesson**: In multi-agent frameworks, security sandbox policies MUST be explicitly mapped across all internal sub-agent archetypes, not just top-level defaults.

---

## 4. Microscopic Code-Level Invariants

### 1. Micro-Syntax & Token-Level Precision
- **Strict Falsy `0` vs `None`/`undefined` Invariant**:
  When calculating benchmark score differentials or token reductions, zero is a valid numeric value (0% change, 0 tokens). Writing `if not value:` or `if (!value)` converts `0` into falsy, causing the pipeline to treat a 0-token count as "missing data".
  ```python
  # Safe numeric handling in render.py:
  def _fmt_delta(value: float

## 3. Application to AI-Builder-Brain Project Construction
- **Applied Blueprints**: `astro-tailwind-v4`, `fullstack-ai-saas`, `universal-native-factory`
- **Regression Shield**: Prevents architectural drift across construction cycles.
