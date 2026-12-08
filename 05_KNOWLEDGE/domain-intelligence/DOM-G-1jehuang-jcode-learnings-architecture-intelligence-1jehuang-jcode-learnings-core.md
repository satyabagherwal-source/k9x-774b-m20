# Domain G — Architecture Intelligence: Architecture Intelligence: 1jehuang-jcode-learnings Core Invariants

<!-- PROVENANCE_START
{
  "source_repository": "1jehuang-jcode-learnings",
  "source_url": "unknown",
  "source_version": "HEAD",
  "license": "Open-Source",
  "timestamp": "2026-12-08T02:12:32.503Z",
  "ai_provider": "universal-multi-artifact-distributor",
  "generator_version": "2.0.0-universal",
  "learning_id": "LEARN-EVO-1jehuang-jcode-learnings",
  "canonical_classification": "domain_intelligence"
}
PROVENANCE_END -->
> **Provenance**: Harvested from [1jehuang-jcode-learnings](unknown) (Revision: `HEAD`).  
> **License**: Open-Source | **Timestamp**: `2026-12-08T02:12:32.503Z`  
> **Learning ID**: `LEARN-EVO-1jehuang-jcode-learnings`


## 1. Domain Taxonomy & Context
- **Canonical Domain**: Domain G (Architecture Intelligence)
- **Secondary Corroborating Domains**: K (Quality & Verification Intelligence), H (Technical Construction Intelligence), M (Feedback & Evolution Intelligence), I (Content & Information Intelligence), D (Research & Knowledge Intelligence), J (Search & Distribution Intelligence), L (Deployment & Operations Intelligence), A (Human & Need Intelligence), B (Product Intelligence), F (Design Intelligence)
- **Confidence Rating**: 74%

## 2. Core Domain Invariants & Discovered Laws
The following architectural invariants have been empirically discovered and recorded from 1jehuang-jcode-learnings:

> **Canonical Learning Artifact**: `07_PROJECT_LEARNING/1jehuang-jcode-learnings.md`  
> **Source**: github ([https://github.com/1jehuang/jcode](https://github.com/1jehuang/jcode))  
> **Source Version**: `ac93e870`  
> **License**: MIT  
> **Synthesized By**: zero-clone-structural-synthesizer  
> **Timestamp**: 2026-12-08T02:12:22.202Z  
> **Learning ID**: `learn-github-1jehuang-jcode`  
> **Pipeline Version**: `2.0.0`  
> **Status**: VERIFIED_EMPIRICAL_INTELLIGENCE  
> **Data Governance**: CLASSIFICATION: PUBLIC. Sanitized against PII/secrets.  
> **Policy Invariant**: Strictly for engineering retrieval and architecture documentation. Distillation prohibited.  

---

# Forensic Learning Record (Deep Inspection): 1jehuang/jcode

> **Canonical Artifact**: `07_PROJECT_LEARNING/1jehuang-jcode-learnings.md`  
> **Source Platform**: GitHub ([https://github.com/1jehuang/jcode](https://github.com/1jehuang/jcode))  
> **Harvest Method**: Full-Spectrum Deep Extraction (Patches, Diffs, Source Code, Post-Mortems)  
> **Harvest Timestamp**: 2026-12-08T02:12:22.070Z  
> **Compliance State**: Free Tier Guaranteed | Strict Rate-Limit Backoff Honored  

---

## 1. Context & Architectural Overview
- **Repository / Resource**: `1jehuang/jcode`
- **Description**: High performance coding agent harness written in Rust, built for heavy multi-agent dev workflows
- **Primary Language / Ecosystem**: Rust
- **Discovered Manifests / Configurations**: Cargo.toml, README.md
- **Stars / Engagement**: 22384 stars

---

## 2. Multi-Dimensional 8-Axis Investigation & Real Code Patches

### D1: Architecture & Structural Boundaries
- Entry configurations inspected via direct stream: Cargo.toml, README.md.
- Evaluated system abstractions and modular contracts.

### Core Architecture Module: `crates/jcode-app-core/examples/browser_size_probe.rs`
```
//! Run with `justrust run --release -p jcode-app-core --example browser_size_probe`.
//! Measures serialization CPU and allocation traffic, not process RSS.
use jcode_app_core::process_memory::estimate_json_bytes;
use serde_json::{Value, json};
use std::hint::black_box;

#[global_allocator]
static ALLOCATOR: jcode_alloc_counter::CountingAllocator = jcode_alloc_counter::CountingAllocator;

fn cpu_ns() -> std::io::Result<u128> {
    Ok(jcode_sys::thread_cpu_time()?.as_nanos())
}
fn sample(
    values: &[Value],
    iterations: usize,
    count: bool,
) -> std::io::Result<(u128, usize, usize)> {
    let start = cpu_ns()?;
    let ((), c) = jcode_alloc_counter::count_thread(|| {
        for _ in 0..iterations {
            for value in values {
                black_box(if count {
                    estimate_json_bytes(black_box(value))
                } else {
                    black_box(value).to_string().len()
                });
            }
        }
    });
    Ok((cpu_ns()? - start, c.calls as usize, c.bytes as usize))
}
fn main() -> std::io::Result<()> {
    let workloads = [
        (
            "small",
            vec![json!({"ok":true,"id":7,"text":"hello"})],
            100_000,
        ),
        (
            "many",
            (0..240)
                .map(|i| json!({"id":i,"label":"click \"é😀\"\n","ok":true}))
                .collect(),
            1_000,
        ),
        (
            "large",
            vec![
                json!({"text":"abc\"\\\n😀".repeat(16_000),"elements":(0..2000).map(|i|json!({"id":i,"text":"label"})).collect::<Vec<_>>()}),
            ],
            200,
        ),
    ];
    for (name, values, iterations) in workloads {
        for value in &values {
            assert_eq!(estimate_json_bytes(value), value.to_string().len());
        }
        sample(&values, 10, false)?;
        sample(&values, 10, true)?;
        let mut old = Vec::new();
        let mut new = Vec::new();
        for round in 0..10 {
            let (a, b) = if round % 2 == 0 {
                (
                    sample(&values, iterations, false)?,
                    sample(&values, iterations, true)?,
                )
            } else {
                let b = sample(&values, iterations, true)?;
                (sample(&values, iterations, false)?, b)
            };
            let old_alloc = sample(&values, 1, false)?;
            let new_alloc = sample(&values, 1, true)?;
            println!(
                "{name} round={round} legacy_cpu_ns={} count_cpu_ns={} legacy_allocs={} count_allocs={} legacy_alloc_bytes={} count_alloc_bytes={}",
                a.0, b.0, old_alloc.1, new_alloc.1, old_alloc.2, new_alloc.2
            );
            old.push(a.0);
            new.push(b.0);
        }
        old.sort_unstable();
        new.sort_unstable();
        println!(
            "{name} median_cpu_ratio={:.4}",
            new[5] as f64 / old[5] as f64
        );
        assert!(new[5] <= old[5], "CPU regression in {name}");
    }
    Ok(())
}

```

### Core Architecture Module: `crates/jcode-app-core/examples/search_projection_probe.rs`
```
//! `justrust run --release -p jcode-app-core --example search_projection_probe`
//! Actual Linux thread CPU, cumulative allocation traffic, not RSS.
//! Hosted optimized 16-round alternating probe, 2026-11-18: small 50 -> 24 ns,
//! many text blocks 4344 -> 1829 ns; 1.5 MB single text allocated 3,000,096
//! -> 96 bytes and 1.95 MB result 3,900,096 -> 96 bytes. Every one of eleven
//! fixture shapes improved CPU, including tool JSON, intent and nested todos.
//! Fixture setup is excluded, projection result destruction is included.
//! A narrower plain-single-block followup eliminated the remaining 96 bytes:
//! small 54 -> 3 ns, many blocks 3306 -> 1183 ns, empty separators 72 -> 56 ns.
//! A generic first/second iterator-chain version was rejected because the
//! empty-separator case regressed 108 -> 144 ns despite fewer allocations.
use jcode_message_types::ContentBlock;
use jcode_session_types::StoredMessage;
#[path = "../src/tool/session_search/searchable_text_fixtures.rs"]
mod fixtures;
#[path = "../src/tool/session_search/searchable_text_legacy.rs"]
mod oracle;
#[path = "../src/tool/session_search/searchable_text.rs"]
mod projection;
use std::hint::black_box;
#[global_allocator]
static ALLOCATOR: jcode_alloc_counter::CountingAllocator = jcode_alloc_counter::CountingAllocator;
fn cpu_ns() -> std::io::Result<u128> {
    Ok(jcode_sys::thread_cpu_time()?.as_nanos())
}
fn execute(msg: &StoredMessage, tools: bool, new: bool) {
    if new {
        black_box(projection::searchable_message_text(black_box(msg), tools));
    } else {
        black_box(oracle::legacy(black_box(msg), tools));
    }
}
fn main() -> std::io::Result<()> {
    for (name, msg, tools) in fixtures::cases() {
        assert_eq!(
            projection::searchable_message_text(&msg, tools),
            oracle::legacy(&msg, tools)
        );
        let mut allocations = vec![];
        for new in [false, true] {
            jcode_alloc_counter::start_global();
            execute(&msg, tools, new);
            let c = jcode_alloc_counter::stop_global();
            allocations.push((c.calls as usize, c.bytes as usize));
        }
        let bytes = msg
            .content
            .iter()
            .map(|b| match b {
                ContentBlock::Text { text, .. } => text.len(),
                ContentBlock::ToolResult { content, .. } => content.len(),
                _ => 0,
            })
            .sum::<usize>();
        let rounds = 16;
        let iterations = (2_000_000 / bytes.max(1)).clamp(16, 20_000);
        let mut samples = [vec![], vec![]];
        for round in 0..rounds {
            for index in [round % 2, 1 - round % 2] {
                let start = cpu_ns()?;
                for _ in 0..iterations {
                    execute(&msg, tools, index == 1);
                }
                samples[index].push((cpu_ns()? - start) / iterations as u128);
            }
        }
        for samples in &mut samples {
            samples.sort_unstable();
        }
        println!(
            "{name}: CPU ns {} -> {}, allocation calls/bytes {:?} -> {:?}",
            samples[0][rounds / 2],
            samples[1][rounds / 2],
            allocations[0],
            allocations[1]
        );
    }
    Ok(())
}

```

### Core Architecture Module: `crates/jcode-app-core/examples/serverless_parity_acceptance.rs`
```
//! Explicit release acceptance probe. Uses the caller's account only for the
//! bootstrap import, then confines tool execution and synthetic session state
//! to a dedicated temporary home/workspace. Never prints grants or credentials.
use anyhow::{Context, Result};
use futures::StreamExt;
use jcode_app_core::provider::Provider;

#[tokio::main]
async fn main() -> Result<()> {
    let _ = tokio_rustls::rustls::crypto::ring::default_provider().install_default();
    let mut args = std::env::args().skip(1);
    let url = args.next().context("gateway URL required")?;
    let provider_name = args.next().unwrap_or_else(|| "anthropic".into());
    let exchange =
        jcode_app_core::serverless_client::bootstrap_serverless_tui_env(&url, &provider_name)
            .await?;
    let provider = jcode_app_core::serverless_client::ServerlessGatewayProvider::from_env()?;
    if let Some(route) = args.next() {
        provider.set_model(&route)?;
    } else if provider_name == "openai" {
        let route = provider
            .model_routes()
            .into_iter()
            .find(|r| {
                r.available
                    && r.api_method.starts_with("openai-oauth@")
                    && r.model.contains("codex")
            })
            .context("no available account-scoped Codex model in actual local catalog")?;
        provider.set_model(
            &jcode_provider_core::RouteSelection::from_model_route(&route).routed_model_spec(),
        )?;
    }
    let sandbox = tempfile::Builder::new()
        .prefix("jcode-parity-acceptance-")
        .tempdir()?;
    for name in ["home", "tmp", "workspace"] {
        std::fs::create_dir(sandbox.path().join(name))?;
    }
    jcode_env::set_var("JCODE_HOME", sandbox.path().join("home"));
    jcode_env::set_var("TMPDIR", sandbox.path().join("tmp"));
    jcode_env::set_var("JCODE_TEST_SESSION", "1");
    jcode_env::set_var("JCODE_SOCKET", sandbox.path().join("acceptance.sock"));
    std::env::set_current_dir(sandbox.path().join("workspace"))?;
    provider.set_working_dir(&std::env::current_dir()?);
    provider.set_session_id(&format!("parity-acceptance-{}", uuid::Uuid::new_v4()));
    let message = jcode_app_core::message::Message {
        role: jcode_app_core::message::Role::User,
        content: vec![jcode_app_core::message::ContentBlock::Text {
            text: "Reply with exactly PARITY_OK. Do not use tools.".into(),
            cache_control: None,
        }]
        .into(),
        timestamp: None,
        tool_duration_ms: None,
    };
    let mut stream = tokio::time::timeout(
        std::time::Duration::from_secs(120),
        provider.complete(&[message], &[], "Release acceptance probe.", None),
    )
    .await??;
    let mut text = String::new();
    while let Some(event) = stream.next().await {
        if let jcode_app_core::message::StreamEvent::TextDelta(delta) = event? {
            text.push_str(&delta);
        }
    }
    anyhow::ensure!(text.trim() == "PARITY_OK", "unexpected acceptance response");
    println!(
        "{}",
        serde_json::json!({"ok":true,"provider":provider_name,"imported_slots":exchange.imported_providers,"exact_model_selected":!provider.model().contains(" ("),"isolated_workspace":true,"reverse_worker_attached":true})
    );
    Ok(())
}

```

### Core Architecture Module: `crates/jcode-app-core/examples/tool_projection_probe.rs`
```
//! Tool JSON-only frozen baseline versus production, alternating thread CPU samples.
//! Run: justrust run --release -p jcode-app-core --example tool_projection_probe
use jcode_message_types::ContentBlock;
use jcode_session_types::StoredMessage;
#[path = "../src/tool/session_search/searchable_text_fixtures.rs"]
mod fixtures;
#[path = "../src/tool/session_search/searchable_text.rs"]
mod projection;
use std::borrow::Cow;
use std::hint::black_box;
#[global_allocator]
static ALLOCATOR: jcode_alloc_counter::CountingAllocator = jcode_alloc_counter::CountingAllocator;
// Frozen pre-change include_tools projection. All fixtures contain only ToolUse.
fn baseline(msg: &StoredMessage) -> Cow<'_, str> {
    let mut parts: Vec<Cow<'_, str>> = msg
        .content
        .iter()
        .filter_map(|block| match block {
            ContentBlock::ToolUse { name, input, .. } => {
                let input = input.to_string();
                Some(Cow::Owned(if input == "null" {
                    format!("[tool call: {name}]")
                } else {
                    format!("[tool call: {name}] {input}")
                }))
            }
            _ => None,
        })
        .collect();
    match parts.len() {
        0 => Cow::Borrowed(""),
        1 => parts.pop().unwrap(),
        _ => Cow::Owned(parts.join("\n")),
    }
}
fn cpu_ns() -> std::io::Result<u128> {
    Ok(jcode_sys::thread_cpu_time()?.as_nanos())
}
fn execute(msg: &StoredMessage, new: bool) {
    if new {
        black_box(projection::searchable_message_text(black_box(msg), true));
    } else {
        black_box(baseline(black_box(msg)));
    }
}
fn cases() -> Vec<(&'static str, StoredMessage)> {
    use serde_json::{Value, json};
    let call = |name: &str, input: Value| ContentBlock::ToolUse {
        id: "call".into(),
        name: name.into(),
        input,
        thought_signature: None,
    };
    vec![
        ("null", fixtures::message(vec![call("bash", Value::Null)])),
        ("tiny-bool", fixtures::message(vec![call("b", json!(true))])),
        (
            "tiny-number",
            fixtures::message(vec![call("bash", json!(12))]),
        ),
        (
            "tiny-object",
            fixtures::message(vec![call("bash", json!({"x":1}))]),
        ),
        (
            "null-string",
            fixtures::message(vec![call("bash", json!("null"))]),
        ),
        (
            "escaped",
            fixtures::message(vec![call("東京\n\"", json!({"x":"\"\\\n\t\u{0000}東京"}))]),
        ),
        (
            "nested",
            fixtures::message(vec![call(
                "todo",
                json!({"a":[null,true,1,{"x":["東京",false]}],"b":{"c":{"d":"payload"}}}),
            )]),
        ),
        (
            "large",
            fixtures::message(vec![call(
                "bash",
                json!({"command":"abc東京\n".repeat(100_000)}),
            )]),
        ),
        (
            "large-array",
            fixtures::message(vec![call(
                "todo",
                json!(
                    (0..10_000)
                        .map(|i| json!({"name":format!("task {i}"),"done":false}))
                        .collect::<Vec<_>>()
                ),
            )]),
        ),
        (
            "multiple",
            fixtures::message(vec![
                call("a", Value::Null),
                call("b", json!({"x":"\""})),
                call("c", json!(42)),
            ]),
        ),
    ]
}
fn main() -> std::io::Result<()> {
    for (name, msg) in cases() {
        assert_eq!(
            projection::searchable_message_text(&msg, true),
            baseline(&msg),
            "{name}"
        );
        let mut allocations = vec![];
        for new in [false, true] {
            jcode_alloc_counter::start_global();
            execute(&msg, new);
            let c = jcode_alloc_counter::stop_global();
            allocations.push((c.calls as usize, c.bytes as usize));
        }
        let size = baseline(&msg).len();
        let rounds = 24;
        let iterations = (8_000_000 / size.max(1)).clamp(16, 100_000);
        let mut samples = [vec![], vec![]];
        for _ in 0..100 {
            execute(&msg, false);
            execute(&msg, true);
        }
        for round in 0..rounds {
            for index in [round % 2, 1 - round % 2] {
                let start = cpu_ns()?;
                for _ in 0..iterations {
                    execute(&msg, index == 1);
                }
                samples[index].push((cpu_ns()? - start) / iterations as u128);
            }
        }
        for samples in &mut samples {
            samples.sort_unstable();
        }
        println!(
            "{name}: CPU ns {} -> {}, allocation calls/bytes {:?} -> {:?}",
            samples[0][rounds / 2],
            samples[1][rounds / 2],
            allocations[0],
            allocations[1]
        );
    }
    Ok(())
}
#[test]
fn tool_serialization_matches_frozen_oracle() {
    for (name, msg) in cases() {
        assert_eq!(
            projection::searchable_message_text(&msg, true),
            baseline(&msg),
            "{name}"
        );
    }
}

```

### Core Architecture Module: `crates/jcode-app-core/src/agent.rs`
```
#![cfg_attr(test, allow(clippy::await_holding_lock))]

#[cfg(test)]
mod cache_monitor_tests;
mod compaction;
mod conversation_reset;
mod environment;
mod idle_hibernation;
mod inline_tail;
mod interrupts;
mod messages;
#[cfg(test)]
mod model_usage_tests;
mod prompting;
mod provider;
mod response_recovery;
mod runtime_recovery;
mod status;
mod streaming;
#[cfg(test)]
mod swarm_reminder_tests;
mod tools;
mod turn_execution;
mod turn_loops;
mod turn_ownership;
pub(crate) use turn_ownership::{
    RuntimeMutationLease, TurnLease, TurnObserver, TurnPublicationPin,
};
mod turn_streaming_mpsc;
mod utils;

use self::streaming::{send_stream_keepalive_mpsc, stream_keepalive_ticker};
use self::tools::{
    cap_sdk_tool_content_for_history, cap_tool_output_for_history, print_tool_summary,
    tool_output_side_pane_images, tool_output_to_content_blocks,
};
use self::utils::trace_enabled;
use crate::build;
use crate::bus::{Bus, BusEvent, SubagentStatus, ToolEvent, ToolStatus};
use crate::cache_tracker::CacheTracker;
use crate::compaction::CompactionEvent;
use crate::id;
use crate::logging;
use crate::message::{
    ContentBlock, Message, Role, StreamEvent, TOOL_OUTPUT_MISSING_TEXT, ToolCall, ToolDefinition,
};
use crate::protocol::{HistoryMessage, ServerEvent};
use crate::provider::{NativeToolResult, Provider, ProviderRuntimeState};
use crate::session::{GitState, Session, SessionStatus, StoredDisplayRole, StoredMessage};
use crate::skill::SkillRegistry;
use crate::tool::{Registry, ToolContext, ToolExecutionMode};
use anyhow::Result;
use futures::StreamExt;
use std::collections::{HashMap, HashSet};
use std::io::{self, Write};
use std::path::PathBuf;
use std::sync::{Arc, LazyLock, Mutex as StdMutex};
use std::time::{Duration, Instant};
use tokio::sync::mpsc;

use interrupts::{NoToolCallOutcome, PostToolInterruptOutcome};
pub use jcode_agent_runtime::{
    BackgroundToolSignal, GracefulShutdownSignal, InterruptSignal, SoftInterruptMessage,
    SoftInterruptQueue, SoftInterruptSource, StreamError,
};

const JCODE_NATIVE_TOOLS: &[&str] = &["selfdev", "desktop_selfdev", "communicate"];
static JCODE_REPO_SOURCE_STATE: LazyLock<(Option<String>, Option<bool>)> = LazyLock::new(|| {
    crate::build::get_repo_dir()
        .map(|repo_dir| {
            (
                build::current_git_hash(&repo_dir).ok(),
                build::is_working_tree_dirty(&repo_dir).ok(),
            )
        })
        .unwrap_or((None, None))
});
static WORKING_GIT_STATE_CACHE: LazyLock<StdMutex<HashMap<PathBuf, Option<GitState>>>> =
    LazyLock::new(|| StdMutex::new(HashMap::new()));
const STREAM_KEEPALIVE_PONG_ID: u64 = 0;

#[path = "agent/cache_request.rs"]
mod cache_request;
use cache_request::kv_cache_request_event;

#[path = "agent/cache_monitor.rs"]
mod cache_monitor;

#[path = "agent/stream_lifecycle.rs"]
mod stream_lifecycle;
use stream_lifecycle::log_agent_provider_stream_lifecycle;

/// Token usage from the last API request
#[derive(Debug, Clone, Default, serde::Serialize)]
pub struct TokenUsage {
    pub input_tokens: u64,
    pub output_tokens: u64,
    pub cache_read_input_tokens: Option<u64>,
    pub cache_creation_input_tokens: Option<u64>,
}

#[derive(Debug, Clone)]
struct RewindUndoSnapshot {
    messages: Vec<StoredMessage>,
    provider_session_id: Option<String>,
    session_provider_session_id: Option<String>,
    visible_message_count: usize,
}

pub struct Agent {
    turn_ownership: turn_ownership::TurnOwnership,
    provider: Arc<dyn Provider>,
    registry: Registry,
    skills: Arc<SkillRegistry>,
    session: Session,
    active_skill: Option<String>,
    allowed_tools: Option<HashSet<String>>,
    disabled_tools: HashSet<String>,
    /// Generation-scoped ownership of this Agent's global tool-policy entry.
    _tool_policy_registration: crate::tool::SessionToolPolicyRegistration,
    /// MCP top-level definition exposure policy captured when the session starts.
    mcp_tools_mode: crate::config::McpToolsMode,
    /// Provider-specific session ID for conversation resume (e.g., Claude Code CLI session)
    provider_session_id: Option<String>,
    /// Last upstream provider (OpenRouter) observed for this session
    last_upstream_provider: Option<String>,
    /// Last observed transport/connection type for this session
    last_connection_type: Option<String>,
    /// Last provider-supplied human-readable transport detail for this session
    last_status_detail: Option<String>,
    /// Pending swarm alerts to inject into the next turn
    pending_alerts: Vec<String>,
    /// Tool call ids observed in the current session transcript.
    tool_call_ids: HashSet<String>,
    /// Tool result ids observed in the current session transcript.
    tool_result_ids: HashSet<String>,
    /// Number of stored session messages already indexed for missing tool-output repair.
    tool_output_scan_index: usize,
    /// Soft interrupt queue: messages to inject at next safe point without cancelling
    /// Uses std::sync::Mutex so it can be accessed without async, even while agent is processing
    soft_interrupt_queue: SoftInterruptQueue,
    /// Signal from client to move the currently executing tool to background
    background_tool_signal: InterruptSignal,
    /// Signal to gracefully stop generation (checkpoint partial response and exit)
    graceful_shutdown: InterruptSignal,
    /// Client-side cache tracking for detecting append-only violations
    cache_tracker: CacheTracker,
    /// Classifies provider-reported KV cache misses for every client.
    kv_cache_monitor: crate::kv_cache_monitor::KvCacheMonitor,
    /// Last token usage from API request (for debug socket queries)
    last_usage: TokenUsage,
    /// Locked tool list: once the first API request is sent, freeze the tool list
    /// to avoid cache invalidation when MCP tools arrive asynchronously.
    /// Cleared on compaction/reset.
    locked_tools: Option<Vec<ToolDefinition>>,
    /// One-shot guard for the async MCP-registration race (#206).
    ///
    /// MCP servers connect on a background task and register `mcp__*` tools
    /// seconds after the session starts (we deliberately do NOT block the first
    /// turn on MCP connection, so the user can talk to the agent immediately).
    /// The first turn therefore locks a snapshot without MCP tools. We allow
    /// exactly one rebuild to pick them up — an intentional, one-time provider
    /// prompt-cache miss. Once that rebuild happens (or we confirm there are no
    /// MCP tools to wait for), this is set so the per-turn registry scan stops.
    /// Reset whenever the tool list is intentionally unlocked.
    mcp_late_register_resolved: bool,
    /// Before/after token counts from the last context-limit auto-recovery,
    /// consumed when the turn loop announces the compaction to clients.
    last_recovery_compaction: Option<(u64, u64, usize)>,
    /// Whether `locked_tools` was built for provider-native deferred MCP
    /// loading. A mid-session model/provider switch can change that
    /// capability; the snapshot must then be rebuilt, or the new provider
    /// would get a surface built for the other path (for example
    /// `mcp_search` without `mcp_call` or any MCP tools).
    locked_tools_native_deferred: bool,
    /// MCP tools already described to the model, either in the locked tool
    /// snapshot or by a late-tool transcript announcement.
    announced_mcp_tools: HashSet<String>,
    /// Transcript index already scanned for MCP tools described there.
    announced_mcp_scan_index: usize,
    /// AGENTS.md is session bootstrap input. Keep the captured text stable so
    /// tool writes do not mutate the provider's cacheable prefix mid-session.
    agents_md_snapshot: (Option<String>, crate::prompt::ContextInfo),
    /// The "Available Skills" system-prompt section is session bootstrap input
    /// too. Installing a skill mid-session must not rewrite the cached system
    /// prefix (that forces a KV cache miss on everything after it), so the
    /// list is frozen here and later installs are announced in the transcript.
    prompt_skills_snapshot: Vec<crate::prompt::SkillInfo>,
    /// Skill names already described to the model, either in the frozen
    /// system-prompt list or by a late-skill transcript announcement.
    announced_skills: HashSet<String>,
    /// Transcript index already scanned for late-skill announcements.
    announced_skills_scan_index: usize,
    /// Whether memory features are enabled for this session
    memory_enabled: bool,
    /// One-step undo snapshot captured before the most recent rewind.
    rewind_undo_snapshot: Option<RewindUndoSnapshot>,
    /// Channel for tools to request stdin input from the user
    stdin_request_tx: Option<tokio::sync::mpsc::UnboundedSender<crate::tool::StdinInputRequest>>,
    /// Canonical reducer-backed view of runtime provider/model selection.
    provider_runtime_state: ProviderRuntimeState,
    /// When true, this session is an inline swarm worker: stream a throttled
    /// output tail to the global bus so the coordinator's inline gallery can
    /// render a live viewport. Off for normal sessions to avoid bus traffic.
    inline_output_tap: bool,
    /// Rolling activity tail (text + tool markers) for the inline output tap.
    /// Persists across turns so the coordinator's viewport never blanks at
    /// turn boundaries or freezes during long tool calls.
    inline_tail: inline_tail::InlineTailBuffer,
    /// Prevent duplicate content uploads when shutdown/finalization is invoked
    /// more than once for the same in-memory agent.
    transcript_telemetry_sent: bool,
    /// A provisional Agent defers the process-level telemetry session until it
    /// commits. Reload reconnects replace it with the resumed session first, so
    /// it never begins or ends one (that was a phantom zero-turn session plus
    /// sync file I/O on every reconnect's accept path).
    telemetry_session_deferred: bool,
    /// Whether reasoning effort was 
```

### Core Architecture Module: `crates/jcode-app-core/src/agent/cache_monitor.rs`
```
use super::*;

impl Agent {
    /// Provider identity used for cache retention lookups. Generic OpenAI is
    /// only refined when the credential mode is explicitly pinned.
    pub(super) fn kv_cache_provider_identity(&self) -> String {
        let name = self.provider.name().to_string();
        if !name.eq_ignore_ascii_case("openai") {
            return name;
        }
        match self.provider.active_explicit_credential() {
            Some(jcode_provider_core::ResolvedCredential::ApiKey) => "openai-api".into(),
            Some(jcode_provider_core::ResolvedCredential::Oauth) => "openai-oauth".into(),
            None => name,
        }
    }

    /// OAuth account serving this request. Prompt caches are per account, so
    /// a failover between accounts must be attributed, not reported as an
    /// unexplained provider eviction.
    pub(super) fn kv_cache_account_identity(&self) -> Option<String> {
        if self.provider.active_resolved_credential()
            != Some(jcode_provider_core::ResolvedCredential::Oauth)
        {
            return None;
        }
        // An unbound runtime authenticates with the globally active account.
        self.provider.oauth_account_label().or_else(|| {
            match jcode_provider_core::parse_provider_hint(self.provider.name()) {
                Some(jcode_provider_core::ActiveProvider::Claude) => {
                    crate::auth::claude::active_account_label()
                }
                Some(jcode_provider_core::ActiveProvider::OpenAI) => {
                    crate::auth::codex::active_account_label()
                }
                _ => None,
            }
        })
    }

    pub(super) fn begin_kv_cache_monitor_request(&mut self, event: &ServerEvent, model: &str) {
        let ServerEvent::KvCacheRequest {
            system_static_hash,
            tools_hash,
            messages_hash,
            message_hashes,
            message_count,
            tool_count,
            ..
        } = event
        else {
            return;
        };
        let provider = self.kv_cache_provider_identity();
        let route = crate::kv_cache_monitor::RequestRoute {
            cache_ttl_secs: crate::provider::cache_ttl_for_provider_model(&provider, Some(model)),
            ttl_is_estimate: crate::provider::cache_ttl_is_estimate(&provider),
            provider,
            model: model.to_string(),
            upstream_provider: self.last_upstream_provider.clone(),
            account: self.kv_cache_account_identity(),
        };
        let signature = crate::kv_cache_monitor::RequestSignature {
            system_static_hash: *system_static_hash,
            tools_hash: *tools_hash,
            tool_count: *tool_count,
            messages_hash: *messages_hash,
            message_hashes: message_hashes.clone(),
            message_count: *message_count,
        };
        self.kv_cache_monitor.begin_request(route, signature);
    }

    /// Classify the completed request's usage. Returns the event to send when
    /// the request missed the KV cache.
    pub(super) fn finish_kv_cache_monitor_request(
        &mut self,
        input: u64,
        cache_read: Option<u64>,
        cache_creation: Option<u64>,
    ) -> Option<ServerEvent> {
        let reusable = crate::compaction::reusable_cache_tokens_from_usage(
            self.provider.name(),
            input,
            cache_read,
            cache_creation,
        );
        let miss = self.kv_cache_monitor.finish_request(reusable, cache_read)?;
        let expected_refresh = matches!(
            miss.reason,
            crate::kv_cache_monitor::MissReason::Compaction
                | crate::kv_cache_monitor::MissReason::DailyRollover
        );
        let label = if expected_refresh {
            "KV_CACHE_REFRESH"
        } else {
            "KV_CACHE_MISS"
        };
        let diagnostic = format!(
            "{label} session={} reason={} harness_caused={} missed={} expected={} read={} documented={:?} detail={:?}",
            self.session.id,
            miss.reason.id(),
            miss.reason.harness_caused(),
            miss.missed_tokens,
            miss.expected_tokens,
            miss.read_tokens,
            miss.documented_cause,
            miss.detail,
        );
        if expected_refresh {
            logging::info(&diagnostic);
        } else {
            logging::warn(&diagnostic);
        }
        Some(ServerEvent::KvCacheMiss {
            reason: miss.reason.id().to_string(),
            harness_caused: miss.reason.harness_caused(),
            missed_tokens: miss.missed_tokens,
            expected_tokens: miss.expected_tokens,
            read_tokens: miss.read_tokens,
            message: miss.message(),
            documented_cause: miss.documented_cause,
        })
    }
}

```

### Core Architecture Module: `crates/jcode-app-core/src/agent/cache_request.rs`
```
use super::*;
use std::hash::{Hash, Hasher};

pub(super) fn stable_hash_str(value: &str) -> u64 {
    let mut hasher = std::collections::hash_map::DefaultHasher::new();
    value.hash(&mut hasher);
    hasher.finish()
}

/// The one place cache signatures encode JSON. A value that cannot be
/// serialized signs as the empty string, the same as before.
fn encode_json<T: serde::Serialize + ?Sized>(value: &T) -> String {
    serde_json::to_string(value).unwrap_or_default()
}

#[cfg(test)]
fn stable_hash_json<T: serde::Serialize + ?Sized>(value: &T) -> u64 {
    stable_hash_str(&encode_json(value))
}

#[cfg(test)]
fn stable_json_len<T: serde::Serialize + ?Sized>(value: &T) -> usize {
    encode_json(value).len()
}

/// The array envelope is independent of each message's cached immutable
/// content. Include current metadata, but do not encode whole transcripts
/// again just to count bytes already accounted for by `SharedContent`.
fn messages_json_len(messages: &[Message]) -> usize {
    2 + messages.len().saturating_sub(1)
        + messages
            .iter()
            .map(Message::serialized_json_bytes)
            .sum::<usize>()
}

fn json_hash_and_len<T: serde::Serialize + ?Sized>(value: &T) -> (u64, usize) {
    let encoded = encode_json(value);
    (stable_hash_str(&encoded), encoded.len())
}

/// Reuse each projected encoding for both the per-message signature and the
/// full JSON array signature. Hash<str> appends a 0xff domain separator, so
/// finish the incrementally written array with the same separator.
fn projected_message_hashes(messages: &[Message]) -> (u64, Vec<u64>) {
    let mut aggregate = std::collections::hash_map::DefaultHasher::new();
    aggregate.write(b"[");
    let mut hashes = Vec::with_capacity(messages.len());
    for (index, message) in messages.iter().enumerate() {
        if index != 0 {
            aggregate.write(b",");
        }
        let projected = crate::message::cache_relevant_message_value(message);
        let encoded = encode_json(&projected);
        hashes.push(stable_hash_str(&encoded));
        aggregate.write(encoded.as_bytes());
    }
    aggregate.write(b"]");
    aggregate.write_u8(0xff);
    (aggregate.finish(), hashes)
}

#[cfg(test)]
fn message_hashes(messages: &[Message]) -> Vec<u64> {
    // Hash the cache-relevant projection, not the raw Message. Raw hashing
    // keys off non-transmitted metadata (timestamp, tool_duration_ms,
    // ReasoningTrace blocks, cache_control markers), which triggers spurious
    // harness:_prefix_changed KV-cache miss reports when the same message is
    // re-serialized with backfilled metadata on the next turn.
    crate::message::cache_relevant_message_hashes(messages)
}

pub(super) fn kv_cache_request_event(
    messages: &[Message],
    tools: &[ToolDefinition],
    system_static: &str,
    ephemeral_messages: &[Message],
) -> ServerEvent {
    // Provider-native deferred definitions are outside the cached prefix.
    // Late MCP discovery must not look like a harness-induced tools change
    // when the provider reports a cache miss for some unrelated reason.
    // Borrow definitions rather than cloning potentially large MCP schemas.
    let eager_tools: Vec<_> = tools.iter().filter(|tool| !tool.defer_loading).collect();
    let (tools_hash, tools_json_chars) = json_hash_and_len(&eager_tools);
    let (messages_hash, message_hashes) = projected_message_hashes(messages);
    let (ephemeral_fingerprint, ephemeral_chars) = json_hash_and_len(ephemeral_messages);
    let ephemeral_hash = if ephemeral_messages.is_empty() {
        None
    } else {
        Some(ephemeral_fingerprint)
    };
    ServerEvent::KvCacheRequest {
        system_static_hash: stable_hash_str(system_static),
        tools_hash,
        messages_hash,
        message_hashes,
        message_count: messages.len(),
        tool_count: eager_tools.len(),
        system_static_chars: system_static.chars().count(),
        tools_json_chars,
        messages_json_chars: messages_json_len(messages),
        ephemeral_hash,
        ephemeral_chars,
        ephemeral_message_count: ephemeral_messages.len(),
    }
}

#[cfg(test)]
#[path = "cache_request/tests.rs"]
mod tests;

```

### Core Architecture Module: `crates/jcode-app-core/src/agent/compaction.rs`
```
use super::*;

impl Agent {
    /// Flush an idle session before optional process replacement. Never abandon
    /// a pending compaction or lose a completed summary that has not been polled.
    pub(crate) fn checkpoint_idle_runtime_upgrade(&mut self) -> Result<()> {
        self.poll_compaction_completion_event();
        let compaction = self.registry.compaction();
        let manager = compaction
            .try_read()
            .map_err(|_| anyhow::anyhow!("compaction state is busy"))?;
        anyhow::ensure!(!manager.is_compacting(), "compaction is still running");
        self.session.compaction = manager.persisted_state().map(Arc::new);
        // Prepared blank sessions also have externally visible IDs. Ordinary
        // save intentionally skips these until the first user message.
        self.session.save_prepared()?;
        let pending = self
            .soft_interrupt_queue
            .try_lock()
            .map_err(|_| anyhow::anyhow!("queued input is busy or poisoned"))?;
        crate::soft_interrupt_store::overwrite(self.session_id(), &pending)?;
        Ok(())
    }

    pub(super) fn note_compaction_applied(&mut self) {
        self.cache_tracker.reset();
        self.kv_cache_monitor.reset();
        self.locked_tools = None;
        self.provider_session_id = None;
        self.session.provider_session_id = None;
    }

    pub fn poll_compaction_completion_event(&mut self) -> Option<CompactionEvent> {
        let provider_messages = self.session.messages_for_provider();
        let compaction = self.registry.compaction();
        let event = match compaction.try_write() {
            Ok(mut manager) => {
                let event = manager.poll_compaction_event_with(&provider_messages);
                if event.is_some() {
                    self.sync_session_compaction_state_from_manager(&manager);
                }
                event
            }
            Err(_) => return None,
        };

        if event.is_some() {
            self.note_compaction_applied();
            self.persist_session_best_effort("compaction completion");
        }

        event
    }

    pub fn request_manual_compaction(&mut self) -> (String, bool) {
        if !self.provider.supports_compaction() {
            return (
                "Manual compaction is not available for this provider.".to_string(),
                false,
            );
        }

        let provider = self.provider.fork();
        let messages = self.session.messages_for_provider();
        let compaction = self.registry.compaction();

        match compaction.try_write() {
            Ok(mut manager) => {
                let stats = manager.stats_with(&messages);
                let status_msg = format!(
                    "**Context Status:**\n\
                    • Messages: {} (active), {} (total history)\n\
                    • Token usage: ~{}k (estimate ~{}k) / {}k ({:.1}%)\n\
                    • Has summary: {}\n\
                    • Compacting: {}",
                    stats.active_messages,
                    stats.total_turns,
                    stats.effective_tokens / 1000,
                    stats.token_estimate / 1000,
                    manager.token_budget() / 1000,
                    stats.context_usage * 100.0,
                    if stats.has_summary { "yes" } else { "no" },
                    if stats.is_compacting {
                        "in progress..."
                    } else {
                        "no"
                    }
                );

                match manager.force_compact_with(&messages, provider) {
                    Ok(()) => (
                        format!(
                            "{}\n\n📦 **Compacting context** (manual) — summarizing older messages in the background to stay within the context window.\n\
                            The summary will be applied automatically when ready.",
                            status_msg
                        ),
                        true,
                    ),
                    Err(reason) => (
                        format!("{status_msg}\n\n⚠ **Cannot compact:** {reason}"),
                        false,
                    ),
                }
            }
            Err(_) => (
                "⚠ Cannot access compaction manager (lock held)".to_string(),
                false,
            ),
        }
    }

    fn is_context_limit_error(error: &str) -> bool {
        crate::compaction::is_context_limit_error(error)
    }

    /// Best-effort emergency recovery after a context-limit error.
    ///
    /// Performs a synchronous hard compaction and resets provider session state,
    /// allowing the caller to retry the same turn immediately.
    pub(super) fn try_auto_compact_after_context_limit(&mut self, error: &str) -> bool {
        if crate::provider::openai_request::is_openai_encrypted_content_too_large_error(error)
            && self.try_recover_oversized_openai_native_compaction()
        {
            return true;
        }
        // A provider HTTP 413 ("request too large") is a *byte-size* failure
        // driven by inline base64 images, not a token-context overflow. Token
        // accounting deliberately undercounts images, so ordinary compaction
        // would not shrink the payload and the retry would 413 again. Strip
        // oversized images first.
        if self.try_recover_after_payload_too_large(error) {
            return true;
        }
        if self.try_recover_after_image_rejection(error) {
            return true;
        }
        if !Self::is_context_limit_error(error) {
            return false;
        }
        if !self.provider.supports_compaction() {
            return false;
        }

        let compaction = self.registry.compaction();

        let (dropped, usage_pct) = match compaction.try_write() {
            Ok(mut manager) => {
                let (dropped, usage_pct) = {
                    let all_messages = self.session.provider_messages();
                    let usage_pct = manager.context_usage_with(all_messages) * 100.0;
                    // Preserve the actual observed/estimated token count rather than
                    // overwriting it with `provider.context_window()`: an upstream route
                    // may reject at a smaller limit (e.g. 64k) than the catalog window (1M).
                    let pre_tokens = manager.effective_token_count_with(all_messages) as u64;
                    let dropped = match manager.hard_compact_with(all_messages) {
                        Ok(dropped) => dropped,
                        Err(reason) => {
                            logging::warn(&format!(
                                "Context-limit auto-recovery failed: hard compact failed ({})",
                                reason
                            ));
                            return false;
                        }
                    };
                    let post_tokens = manager.token_estimate_with(all_messages) as u64;
                    self.last_recovery_compaction = Some((pre_tokens, post_tokens, dropped));
                    (dropped, usage_pct)
                };
                self.sync_session_compaction_state_from_manager(&manager);
                (dropped, usage_pct)
            }
            Err(_) => {
                logging::warn("Context-limit auto-recovery skipped: compaction manager lock busy");
                return false;
            }
        };

        self.cache_tracker.reset();
        self.kv_cache_monitor.reset();
        self.locked_tools = None;
        self.provider_session_id = None;
        self.session.provider_session_id = None;

        logging::warn(&format!(
            "Context limit exceeded; auto-compacted and retrying (dropped {} messages, usage was {:.1}%)",
            dropped, usage_pct
        ));
        crate::runtime_memory_log::emit_event(
            crate::runtime_memory_log::RuntimeMemoryLogEvent::new(
                "auto_compaction_applied",
                "context_limit_auto_compaction",
            )
            .with_session_id(self.session.id.clone())
            .with_detail(format!(
                "dropped_messages={dropped},usage_pct={usage_pct:.1}"
            ))
            .force_attribution(),
        );

        true
    }

    /// Client notice for the context-limit auto-recovery that just ran,
    /// carrying its measured before/after token counts.
    pub(super) fn take_recovery_compaction_event(&mut self) -> crate::protocol::ServerEvent {
        let stats = self.last_recovery_compaction.take();
        crate::protocol::ServerEvent::Compaction {
            trigger: "auto_recovery".to_string(),
            pre_tokens: stats.map(|(pre, _, _)| pre),
            post_tokens: stats.map(|(_, post, _)| post),
            tokens_saved: stats.map(|(pre, post, _)| pre.saturating_sub(post)),
            duration_ms: None,
            messages_dropped: stats.map(|(_, _, dropped)| dropped),
            messages_compacted: None,
            summary_chars: None,
            active_messages: None,
        }
    }

    /// Best-effort recovery after a provider HTTP 413 "request too large" error.
    ///
    /// This failure is caused by the serialized request body (dominated by inline
    /// base64 images) exceeding the provider's size cap, which is independent of
    /// the token context window. We strip oversized images from the persisted
    /// transcript, oldest-first, down to a conservative byte budget and reset the
    /// provider session/cache so the caller can retry the same turn immediately.
    fn try_recover_after_payload_too_large(&mut self, error: &str) -> bool {
        if !crate::compaction::is_request_payload_too_large_error(error) {
            return false;
        }

        let stripped = self
            .session
            .strip_oversized_images(crate::compaction::PAYLOAD_IMAGE_CHAR_BUDGET);
        if stripped == 0 {
            logg
```

### Core Architecture Module: `crates/jcode-app-core/src/agent/conversation_reset.rs`
```
use super::*;

impl Agent {
    /// Clear conversation history
    pub fn clear(&mut self) {
        let preserve_canary = self.session.is_canary;
        let preserve_testing_build = self.session.testing_build.clone();
        let preserve_debug = self.session.is_debug;
        let preserve_working_dir = self.session.working_dir.clone();

        self.session.mark_closed();
        self.finish_concurrency_tracking();
        self.persist_session_best_effort("pre-clear session close state");

        let mut new_session = Session::create(None, None);
        // begin_concurrency_tracking below writes the presence markers.
        new_session.mark_active_unregistered();
        new_session.model = Some(self.provider_model());
        new_session.provider_key = self.provider_key_for_new_session();
        new_session.is_canary = preserve_canary;
        new_session.testing_build = preserve_testing_build;
        new_session.is_debug = preserve_debug;
        new_session.working_dir = preserve_working_dir;
        new_session.ensure_initial_session_context_message();

        self.session = new_session;
        self.provider.set_session_id(&self.session.id);
        self.begin_concurrency_tracking();
        self._tool_policy_registration = crate::tool::register_session_tool_policy(
            &self.session.id,
            self.allowed_tools.clone(),
            self.disabled_tools.clone(),
        );
        self.refresh_agents_md_snapshot();
        self.reconcile_explicit_provider_pin_route();
        self.reset_runtime_state_for_session_change();
        self.provider_session_id = None;
        self.seed_compaction_from_session();
    }

    /// Clear provider session so the next turn sends full context.
    pub fn reset_provider_session(&mut self) {
        self.provider_session_id = None;
        self.session.provider_session_id = None;
        self.persist_session_best_effort("provider session reset");
    }

    /// Rewind the conversation to a 1-based visible transcript message index.
    ///
    /// The index is interpreted against the same rendered transcript the TUI
    /// numbers in `/rewind` (user/assistant entries only, tool cards and
    /// system notices excluded). Mapping through raw stored messages instead
    /// would count tool-result messages the UI never numbers, sending
    /// `/rewind N` far earlier than the on-screen message N (issue #432).
    ///
    /// Provider-side resumable sessions are reset so the next request sends the
    /// truncated context from scratch instead of continuing from a stale upstream
    /// conversation.
    pub fn rewind_to_message(&mut self, message_index: usize) -> Result<usize, String> {
        let targets = self.session.rewind_target_stored_indices();
        let message_count = targets.len();
        if message_index == 0 || message_index > message_count {
            return Err(format!(
                "Invalid message number: {}. Valid range: 1-{}",
                message_index, message_count
            ));
        }
        let stored_len = targets[message_index - 1] + 1;

        let removed = message_count - message_index;
        self.rewind_undo_snapshot = Some(RewindUndoSnapshot {
            messages: self.session.messages.clone(),
            provider_session_id: self.provider_session_id.clone(),
            session_provider_session_id: self.session.provider_session_id.clone(),
            visible_message_count: message_count,
        });
        self.session.truncate_messages(stored_len);
        self.session.updated_at = chrono::Utc::now();
        self.provider_session_id = None;
        self.session.provider_session_id = None;
        self.cache_tracker.reset();
        self.kv_cache_monitor.reset();
        self.locked_tools = None;
        self.reset_tool_output_tracking();
        self.persist_session_best_effort("conversation rewind");
        Ok(removed)
    }

    pub fn undo_rewind(&mut self) -> Result<usize, String> {
        let Some(snapshot) = self.rewind_undo_snapshot.take() else {
            return Err("No rewind to undo.".to_string());
        };

        let current_count = self.session.rewind_target_count();
        let restored = snapshot.visible_message_count.saturating_sub(current_count);
        self.session.replace_messages(snapshot.messages);
        self.provider_session_id = snapshot.provider_session_id;
        self.session.provider_session_id = snapshot.session_provider_session_id;
        self.session.updated_at = chrono::Utc::now();
        self.cache_tracker.reset();
        self.kv_cache_monitor.reset();
        self.locked_tools = None;
        self.reset_tool_output_tracking();
        self.persist_session_best_effort("conversation rewind undo");
        Ok(restored)
    }
}

```

### Core Architecture Module: `crates/jcode-app-core/src/agent/environment.rs`
```
use super::{Agent, JCODE_REPO_SOURCE_STATE, WORKING_GIT_STATE_CACHE};
use crate::logging;
use crate::session::{EnvSnapshot, GitState};
use chrono::Utc;
use std::path::Path;

#[derive(Clone, Copy, Debug, PartialEq, Eq)]
pub(super) enum EnvSnapshotDetail {
    Minimal,
    Full,
}

pub(super) fn cached_git_state_for_dir(
    dir: &Path,
    git_state_for_dir: impl Fn(&Path) -> Option<GitState>,
) -> Option<GitState> {
    let cache_key = dir.to_path_buf();
    if let Ok(cache) = WORKING_GIT_STATE_CACHE.lock()
        && let Some(state) = cache.get(&cache_key)
    {
        return state.clone();
    }

    let state = git_state_for_dir(dir);
    if let Ok(mut cache) = WORKING_GIT_STATE_CACHE.lock() {
        cache.insert(cache_key, state.clone());
    }
    state
}

/// Git state for an env snapshot without waiting on `git` subprocesses.
/// A cold directory returns `None` now and is filled in the background, so
/// the next snapshot for it is complete. Resume and create are on the
/// first-frame path, and a reload resumes every session at once.
fn git_state_for_snapshot(dir: &Path) -> Option<GitState> {
    static IN_FLIGHT: std::sync::LazyLock<
        std::sync::Mutex<std::collections::HashSet<std::path::PathBuf>>,
    > = std::sync::LazyLock::new(Default::default);
    let key = dir.to_path_buf();
    if let Ok(cache) = WORKING_GIT_STATE_CACHE.lock()
        && let Some(state) = cache.get(&key)
    {
        return state.clone();
    }
    let first = IN_FLIGHT
        .lock()
        .map(|mut set| set.insert(key.clone()))
        .unwrap_or(false);
    if first {
        let spawned = std::thread::Builder::new()
            .name("jcode-git-state".to_string())
            .spawn(move || {
                let _ = cached_git_state_for_dir(&key, super::utils::git_state_for_dir);
                if let Ok(mut set) = IN_FLIGHT.lock() {
                    set.remove(&key);
                }
            });
        if spawned.is_err()
            && let Ok(mut set) = IN_FLIGHT.lock()
        {
            set.remove(dir);
        }
    }
    None
}

impl Agent {
    /// Set logging context for this agent's session/provider
    pub(super) fn set_log_context(&self) {
        logging::set_session(&self.session.id);
        // Log the profile this session actually talks to. `name()` is the
        // stable machine id for the provider class, which the multiplexing
        // slot reports as `OpenRouter` (a concrete runtime instance reports
        // `openrouter`); that slot also serves every direct OpenAI-compatible
        // profile, so it tagged DeepSeek sessions `prv:OpenRouter` /
        // `prv:openrouter` (issue #1286).
        logging::set_provider_info(&self.provider.display_name(), &self.provider.model());
    }

    /// Record a lightweight environment snapshot for post-mortem debugging
    pub(super) fn log_env_snapshot(&mut self, reason: &str) {
        self.record_env_snapshot_inner(reason, true);
    }

    /// Record the snapshot without saving. For callers that persist the
    /// session right afterwards anyway (resume), so one save covers both.
    /// Each save of a session with a large compaction blob can force a full
    /// snapshot rewrite, and resume used to pay for two.
    pub(super) fn log_env_snapshot_unsaved(&mut self, reason: &str) {
        self.record_env_snapshot_inner(reason, false);
    }

    fn record_env_snapshot_inner(&mut self, reason: &str, persist: bool) {
        let snapshot = self.build_env_snapshot(reason, self.env_snapshot_detail());
        self.session.record_env_snapshot(snapshot.clone());
        if persist && !self.session.messages.is_empty() {
            self.persist_session_best_effort("environment snapshot");
        }
        if let Ok(json) = serde_json::to_string(&snapshot) {
            logging::info(&format!("ENV_SNAPSHOT {}", json));
        } else {
            logging::info("ENV_SNAPSHOT {}");
        }
    }

    pub(super) fn env_snapshot_detail(&self) -> EnvSnapshotDetail {
        if self.session.visible_conversation_message_count() == 0 {
            EnvSnapshotDetail::Minimal
        } else {
            EnvSnapshotDetail::Full
        }
    }

    pub(super) fn build_env_snapshot(
        &self,
        reason: &str,
        detail: EnvSnapshotDetail,
    ) -> EnvSnapshot {
        let (jcode_git_hash, jcode_git_dirty) = match detail {
            // Never block on the git subprocesses behind this LazyLock: warm
            // it in the background and report unknown until it is ready.
            EnvSnapshotDetail::Full => match std::sync::LazyLock::get(&JCODE_REPO_SOURCE_STATE) {
                Some(state) => state.clone(),
                None => {
                    static WARMING: std::sync::Once = std::sync::Once::new();
                    WARMING.call_once(|| {
                        let _ = std::thread::Builder::new()
                            .name("jcode-repo-state".to_string())
                            .spawn(|| {
                                std::sync::LazyLock::force(&JCODE_REPO_SOURCE_STATE);
                            });
                    });
                    (None, None)
                }
            },
            EnvSnapshotDetail::Minimal => (None, None),
        };

        let working_dir = self.session.working_dir.clone();
        let working_git = match detail {
            EnvSnapshotDetail::Full => working_dir
                .as_deref()
                .and_then(|dir| git_state_for_snapshot(Path::new(dir))),
            EnvSnapshotDetail::Minimal => None,
        };

        EnvSnapshot {
            captured_at: Utc::now(),
            reason: reason.to_string(),
            session_id: self.session.id.clone(),
            working_dir,
            provider: self.provider.name().to_string(),
            model: self.provider.model().to_string(),
            jcode_version: jcode_build_meta::version().to_string(),
            jcode_git_hash,
            jcode_git_dirty,
            os: std::env::consts::OS.to_string(),
            arch: std::env::consts::ARCH.to_string(),
            pid: std::process::id(),
            is_selfdev: self.session.is_self_dev(),
            is_debug: self.session.is_debug,
            is_canary: self.session.is_canary,
            testing_build: self.session.testing_build.clone(),
            working_git,
        }
    }
}

#[cfg(test)]
mod tests {
    use super::*;
    use crate::message::{Message, ToolDefinition};
    use crate::provider::{EventStream, Provider};
    use crate::tool::Registry;
    use anyhow::Result;
    use async_trait::async_trait;
    use std::sync::Arc;

    /// A stand-in for the multiplexing OpenRouter slot: the machine-facing
    /// `name()` is the transport, while the runtime it executes is a direct
    /// OpenAI-compatible profile. A concrete runtime instance reports the
    /// lowercase `openrouter` instead; both tag the same sessions.
    struct MultiplexedSlotProvider;

    #[async_trait]
    impl Provider for MultiplexedSlotProvider {
        async fn complete(
            &self,
            _messages: &[Message],
            _tools: &[ToolDefinition],
            _system: &str,
            _resume_session_id: Option<&str>,
        ) -> Result<EventStream> {
            Err(anyhow::anyhow!(
                "the log context test never completes a call"
            ))
        }

        fn name(&self) -> &str {
            "OpenRouter"
        }

        fn display_name(&self) -> String {
            "DeepSeek".to_string()
        }

        fn fork(&self) -> Arc<dyn Provider> {
            Arc::new(MultiplexedSlotProvider)
        }
    }

    /// The log prefix must name the profile the session talks to. `name()` is
    /// the transport slot that also serves every direct OpenAI-compatible
    /// profile, so it tagged DeepSeek sessions as `prv:openrouter` (issue #1286).
    #[tokio::test]
    async fn log_context_names_the_profile_not_the_transport_slot() {
        // `Agent::new` only builds in-memory session state, so the test needs
        // no `JCODE_HOME`, and it must not set one either: the crate's tests
        // run in parallel.
        let provider: Arc<dyn Provider> = Arc::new(MultiplexedSlotProvider);
        let registry = Registry::new(provider.clone()).await;
        let agent = Agent::new(provider, registry);

        agent.set_log_context();

        let context = logging::current_context_snapshot();
        assert_eq!(
            context.provider.as_deref(),
            Some("DeepSeek"),
            "the log prefix must name the profile, not the slot"
        );
    }
}

```


### D2: Asynchronous State & Concurrency
- Analyzed concurrency guarantees, async pipelines, and event handling from PR resolutions and commit changes.

### D3: Error Boundaries, Recovery & Rollbacks
- Exception handling patterns and defect resolutions extracted from closed production bug issues:
- **Issue #2574** (2026-12-06): **master tip 32dae07db red: rustfmt drift, unused imports and a broken setup-hints test on top of the stale Cargo.lock**
  *Symptoms*: ### Summary Master tip 32dae07db fails its own Format, Quality Guardrails and Build & Test gates beyond the already-reported stale Cargo.lock (#2561). Three new classes:  1. rustfmt drift in `crates/jcode-app-core/src/serverless_client/conversation.rs` (`cargo fmt -- --check` fails). 2. `cargo clippy --all-targets --all-features -- -D warnings` fails in `jcode-setup-hints`: unused `use std::process::Command` imports in `crates/jcode-setup-hints/src/keymap/macos_hotkeys.rs` (`read_symbolic_hotkeys`, `read_ghostty_keybinds`) and `crates/jcode-setup-hints/src/keymap/terminal.rs` (`read_ghostty_keybinds`), all superseded by `jcode_env::command`; plus `field_reassign_with_default` in `setup_hints_tests.rs`. 3. `setup_hints_tests::first_three_launches_can_include_hotkey_notice_too` fails: it builds a state with `hotkey_configured: true` but relies on `startup_spawn_hint_dismissed` being false, while the Default impl flips it to true (opt-in suppression), so `startup_hints_for_launch` returns None.  The size-budget ratchets also fail after the +31 LOC growth in `src/cli/provider_init.rs` and the new 1283-LOC `src/cli/provider_init_tests.rs` from this tip's serverless routing change.  ### Steps to reproduce 1. `git checkout 32dae07db` 2. `cargo fmt -- --check` (fails on conversation.rs) 3. `cargo clippy --all-targets --all-features -- -D warnings` (fails in jcode-setup-hints) 4. `cargo test -p jcode-setup-hints --lib` (first_three_launches_can_include_hotkey_notice_too panics)  ### E

- **Issue #2572** (2026-12-06): **Windows build fails after lock fix: jcode-sys power-plan module needs Win32_System_Registry feature**
  *Symptoms*: Commit e8f74cbb6 (jcode-sys: safe wrappers for Windows hotkey listener and power-plan lid action) imports six Power\* functions from `windows_sys::Win32::System::Power` in `crates/jcode-sys/src/windows.rs:707`:  ```rust use windows_sys::Win32::System::Power::{     PowerGetActiveScheme, PowerReadACValueIndex, PowerReadDCValueIndex, PowerSetActiveScheme,     PowerWriteACValueIndex, PowerWriteDCValueIndex, }; ```  In windows-sys 0.59.0 those six symbols are cfg-gated on `Win32_System_Registry`, not `Win32_System_Power` (see the crate source: `#[cfg(feature = "Win32_System_Registry")] windows_targets::link!("powrprof.dll" ... fn PowerGetActiveScheme(...))`). `crates/jcode-sys/Cargo.toml` declares `Win32_System_Power` but not `Win32_System_Registry`, so every `cargo build/test` that compiles jcode-sys fails:  ``` error[E0432]: unresolved imports `windows_sys::Win32::System::Power::PowerGetActiveScheme`, ...   --> crates\jcode-sys\src\windows.rs:708:9 ```  Master never noticed because its Windows jobs die earlier: `cargo metadata --locked` fails on the stale lock (#2561) before any Windows compilation starts. The break is visible on any branch carrying the lock fix (#2562): PRs #2568/#2570/#2571 Windows jobs hit E0432 in the "Run Windows hotkey and power tests" step.  Fix: add `"Win32_System_Registry"` to the windows-sys features list in `crates/jcode-sys/Cargo.toml` (one line). The power-plan wrappers only use these six imports plus `GUID`, so no other feature is missing.  Repro: 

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

### Incident Patch 1: `d20775b1` (2026-12-07)
**Commit Message**: Propagate probe, routing and billing failures without panicking

**File**: `crates/jcode-app-core/examples/browser_size_probe.rs` (modified, +19/-14)
```diff
@@ -7,11 +7,15 @@ use std::hint::black_box;
 #[global_allocator]
 static ALLOCATOR: jcode_alloc_counter::CountingAllocator = jcode_alloc_counter::CountingAllocator;
 
-fn cpu_ns() -> u128 {
-    jcode_sys::thread_cpu_time().expect("cpu clock").as_nanos()
+fn cpu_ns() -> std::io::Result<u128> {
+    Ok(jcode_sys::thread_cpu_time()?.as_nanos())
 }
-fn sample(values: &[Value], iterations: usize, count: bool) -> (u128, usize, usize) {
-    let start = cpu_ns();
+fn sample(
+    values: &[Value],
+    iterations: usize,
+    count: bool,
+) -> std::io::Result<(u128, usize, usize)> {
+    let start = cpu_ns()?;
     let ((), c) = jcode_alloc_counter::count_thread(|| {
         for _ in 0..iterations {
             for value in values {
@@ -23,9 +27,9 @@ fn sample(values: &[Value], iterations: usize, count: bool) -> (u128, usize, usi
             }
         }
     });
-    (cpu_ns() - start, c.calls as usize, c.bytes as usize)
+    Ok((cpu_ns()? - start, c.calls as usize, c.bytes as usize))
 }
-fn main() {
+fn main() -> std::io::Result<()> {
     let workloads = [
         (
             "small",
@@ -51,22 +55,22 @@ fn main() {
         for value in &values {
             assert_eq!(estimate_json_bytes(value), value.to_string().len());
         }
-        sample(&values, 10, false);
-        sample(&values, 10, true);
+        sample(&values, 10, false)?;
+        sample(&values, 10, true)?;
         let mut old = Vec::new();
         let mut new = Vec::new();
         for round in 0..10 {
             let (a, b) = if round % 2 == 0 {
                 (
-                    sample(&values, iterations, false),
-                    sample(&values, iterations, true),
+                    sample(&values, iterations, false)?,
+                    sample(&values, iterations, true)?,
                 )
             } else {
-                let b = sample(&values, iterations, true);
-                (sample(&values, iterations, false), b)
+                let b = sample(&values, iterations, true)?;
+                (sample(&values, iterations, false)?, b)
             };
-            let old_alloc = sample(&values, 1, false);
-            let new_alloc = sample(&values, 1, true);
+            let old_alloc = sample(&values, 1, false)?;
+            let new_alloc = sample(&values, 1, true)?;
             println!(
                 "{name} round={round} legacy_cpu_ns={} count_cpu_ns={} legacy_allocs={} count_allocs={} legacy_alloc_bytes={} count_alloc_bytes={}",
                 a.0, b.0, old_alloc.1, new_alloc.1, old_alloc.2, new_alloc.2
@@ -82,4 +86,5 @@ fn main() {
         );
         assert!(new[5] <= old[5], "CPU regression in {name}");
     }
+    Ok(())
 }
```

**File**: `crates/jcode-app-core/examples/search_projection_probe.rs` (modified, +6/-5)
```diff
@@ -20,8 +20,8 @@ mod projection;
 use std::hint::black_box;
 #[global_allocator]
 static ALLOCATOR: jcode_alloc_counter::CountingAllocator = jcode_alloc_counter::CountingAllocator;
-fn cpu_ns() -> u128 {
-    jcode_sys::thread_cpu_time().expect("cpu clock").as_nanos()
+fn cpu_ns() -> std::io::Result<u128> {
+    Ok(jcode_sys::thread_cpu_time()?.as_nanos())
 }
 fn execute(msg: &StoredMessage, tools: bool, new: bool) {
     if new {
@@ -30,7 +30,7 @@ fn execute(msg: &StoredMessage, tools: bool, new: bool) {
         black_box(oracle::legacy(black_box(msg), tools));
     }
 }
-fn main() {
+fn main() -> std::io::Result<()> {
     for (name, msg, tools) in fixtures::cases() {
         assert_eq!(
             projection::searchable_message_text(&msg, tools),
@@ -57,11 +57,11 @@ fn main() {
         let mut samples = [vec![], vec![]];
         for round in 0..rounds {
             for index in [round % 2, 1 - round % 2] {
-                let start = cpu_ns();
+                let start = cpu_ns()?;
                 for _ in 0..iterations {
                     execute(&msg, tools, index == 1);
                 }
-                samples[index].push((cpu_ns() - start) / iterations as u128);
+                samples[index].push((cpu_ns()? - start) / iterations as u128);
             }
         }
         for samples in &mut samples {
@@ -75,4 +75,5 @@ fn main() {
             allocations[1]
         );
     }
+    Ok(())
 }
```

**File**: `crates/jcode-app-core/examples/tool_projection_probe.rs` (modified, +6/-5)
```diff
@@ -33,8 +33,8 @@ fn baseline(msg: &StoredMessage) -> Cow<'_, str> {
         _ => Cow::Owned(parts.join("\n")),
     }
 }
-fn cpu_ns() -> u128 {
-    jcode_sys::thread_cpu_time().expect("cpu clock").as_nanos()
+fn cpu_ns() -> std::io::Result<u128> {
+    Ok(jcode_sys::thread_cpu_time()?.as_nanos())
 }
 fn execute(msg: &StoredMessage, new: bool) {
     if new {
@@ -105,7 +105,7 @@ fn cases() -> Vec<(&'static str, StoredMessage)> {
         ),
     ]
 }
-fn main() {
+fn main() -> std::io::Result<()> {
     for (name, msg) in cases() {
         assert_eq!(
             projection::searchable_message_text(&msg, true),
@@ -129,11 +129,11 @@ fn main() {
         }
         for round in 0..rounds {
             for index in [round % 2, 1 - round % 2] {
-                let start = cpu_ns();
+                let start = cpu_ns()?;
                 for _ in 0..iterations {
                     execute(&msg, index == 1);
                 }
-                samples[index].push((cpu_ns() - start) / iterations as u128);
+                samples[index].push((cpu_ns()? - start) / iterations as u128);
             }
         }
         for samples in &mut samples {
@@ -147,6 +147,7 @@ fn main() {
             allocations[1]
         );
     }
+    Ok(())
 }
 #[test]
 fn tool_serialization_matches_frozen_oracle() {
```

**File**: `crates/jcode-app-core/src/agent/turn_execution.rs` (modified, +8/-6)
```diff
@@ -35,14 +35,16 @@ impl Agent {
         // be restored on the runtime host.
         let expected = account_route.and_then(jcode_provider_core::oauth_account_label);
         let observed = self.provider.oauth_account_label();
-        if crate::session_policy::saved_account_mismatch(
-            expected,
-            observed.as_deref(),
-            self.provider.name() == "serverless-byok",
-        ) {
+        if let Some(expected) = expected
+            && crate::session_policy::saved_account_mismatch(
+                Some(expected),
+                observed.as_deref(),
+                self.provider.name() == "serverless-byok",
+            )
+        {
             anyhow::bail!(
                 "Saved account '{}' could not be restored for this session. Select an available account using /model or /login before sending a request.",
-                expected.expect("an account mismatch requires a saved account pin")
+                expected
             );
         }
         match self.session.migration_lease_block() {
```

**File**: `crates/jcode-app-core/src/serverless_client.rs` (modified, +1/-1)
```diff
@@ -115,7 +115,7 @@ pub async fn bootstrap_serverless_tui_env(
     };
     let routing = routing_manifest::collect(&creds, &vault_keys, &api_slots);
     let fingerprint =
-        routing_manifest::fingerprint(gateway_url, &account_token, provider, &creds, &routing);
+        routing_manifest::fingerprint(gateway_url, &account_token, provider, &creds, &routing)?;
     let ex = match load_cached_grant(&fingerprint, now_unix_s()) {
         Some(ex) => {
             // A downgrade or load-balanced legacy gateway must not revive an
```

**File**: `crates/jcode-app-core/src/serverless_client/routing_manifest.rs` (modified, +4/-4)
```diff
@@ -100,7 +100,7 @@ pub(super) fn fingerprint(
     provider: &str,
     credentials: &HashMap<String, String>,
     routing: &VaultRoutingManifest,
-) -> String {
+) -> serde_json::Result<String> {
     use sha2::{Digest, Sha256};
     let mut hash = Sha256::new();
     // Separate namespace guarantees grants cached before policy support miss.
@@ -111,8 +111,8 @@ pub(super) fn fingerprint(
         provider,
         credentials,
     ));
-    hash.update(serde_json::to_vec(routing).expect("routing manifest serializes"));
-    format!("{:x}", hash.finalize())
+    hash.update(serde_json::to_vec(routing)?);
+    Ok(format!("{:x}", hash.finalize()))
 }
 
 #[cfg(test)]
@@ -297,7 +297,7 @@ mod tests {
         });
         let credentials = HashMap::from([("anthropic".into(), "unchanged-secret".into())]);
         let fingerprint = |routing: &VaultRoutingManifest| {
-            super::fingerprint("https://x", "account", "anthropic", &credentials, routing)
+            super::fingerprint("https://x", "account", "anthropic", &credentials, routing).unwrap()
         };
         let before = fingerprint(&manifest);
         assert_ne!(
```

**File**: `crates/jcode-app-core/src/tool/session_search/searchable_text.rs` (modified, +4/-4)
```diff
@@ -90,10 +90,10 @@ pub(super) fn searchable_message_text(msg: &StoredMessage, include_tools: bool)
             _ => None,
         })
         .collect();
-    match parts.len() {
-        0 => Cow::Borrowed(""),
-        1 => parts.pop().unwrap(),
-        _ => Cow::Owned(parts.join("\n")),
+    if parts.len() < 2 {
+        parts.pop().unwrap_or(Cow::Borrowed(""))
+    } else {
+        Cow::Owned(parts.join("\n"))
     }
 }
 
```

**File**: `crates/jcode-core/src/env.rs` (modified, +4/-1)
```diff
@@ -1,3 +1,6 @@
 //! jcode's environment access. See [`jcode_env`]: mutations go to an
 //! in-process overlay rather than the real (unsafe to mutate) process env.
-pub use jcode_env::*;
+pub use jcode_env::{
+    EnvVarGuard, apply, apply_tokio, cache_dir, command, config_dir, data_dir, home_dir,
+    overlay_entries, remove_var, set_var, tokio_command, var, var_os, vars, vars_os,
+};
```

---

### Incident Patch 2: `a15b4376` (2026-12-07)
**Commit Message**: style: fix formatting blocking release CI

**File**: `crates/jcode-serverless-tui/src/runtime.rs` (modified, +3/-1)
```diff
@@ -153,7 +153,9 @@ pub(super) fn run() -> Result<()> {
     Ok(())
 }
 
-pub(super) fn dashboard_lock(shared: &Mutex<DashboardState>) -> std::sync::MutexGuard<'_, DashboardState> {
+pub(super) fn dashboard_lock(
+    shared: &Mutex<DashboardState>,
+) -> std::sync::MutexGuard<'_, DashboardState> {
     shared.lock().unwrap_or_else(|poisoned| {
         eprintln!("dashboard state lock poisoned, recovering last available snapshot");
         shared.clear_poison();
```

**File**: `crates/jcode-tui/src/tui/app/remote/reconnect.rs` (modified, +3/-1)
```diff
@@ -822,7 +822,9 @@ pub(in crate::tui::app) async fn handle_post_connect<B: ratatui::backend::Backen
         if !app.reload_info.is_empty() {
             app.push_display_message(DisplayMessage::system(app.reload_info.join(" · ")));
         } else if has_reload_ctx_for_session {
-            app.push_display_message(DisplayMessage::system("Reload context restored.".to_string()));
+            app.push_display_message(DisplayMessage::system(
+                "Reload context restored.".to_string(),
+            ));
         }
     }
 
```

---

### Incident Patch 3: `d4a6da30` (2026-12-07)
**Commit Message**: Handle vault and gateway failures and fix provider borrow

**File**: `crates/jcode-base/src/provider/multi_provider.rs` (modified, +1/-1)
```diff
@@ -237,7 +237,7 @@ impl MultiProvider {
                     format!(
                         "{} ({})",
                         Self::provider_label(target_provider),
-                        crate::auth::account_store::account_display_name(&label)
+                        crate::auth::account_store::account_display_name(label)
                     )
                 })
                 .unwrap_or_else(|| {
```

**File**: `crates/jcode-serverless/src/auth_proxy.rs` (modified, +18/-3)
```diff
@@ -94,11 +94,13 @@ impl TenantGrantSigner {
     }
 }
 
+type RefreshLocks = HashMap<(String, String), Arc<tokio::sync::Mutex<()>>>;
+
 /// Secret vault held exclusively inside the Auth Proxy process.
 #[derive(Default, Clone)]
 pub struct TenantSecretVault {
     state: Arc<RwLock<VaultState>>,
-    refresh_locks: Arc<std::sync::Mutex<HashMap<(String, String), Arc<tokio::sync::Mutex<()>>>>>,
+    refresh_locks: Arc<std::sync::Mutex<RefreshLocks>>,
     persistence: Option<Arc<persistence::VaultFile>>,
 }
 
@@ -132,7 +134,10 @@ impl TenantSecretVault {
     }
 
     pub fn get(&self, tenant_key: &str, provider: &str) -> Option<SecretString> {
-        self.flush_pending().ok()?;
+        if let Err(err) = self.flush_pending() {
+            eprintln!("auth proxy vault flush failed: {err}");
+            return None;
+        }
         let map = self.state.read().unwrap_or_else(|e| e.into_inner());
         if !self.persistence_ready() {
             return None;
@@ -358,7 +363,17 @@ async fn handle_connection(
     {
         let lookup_provider = requested_provider.as_deref().unwrap_or(&provider);
         let rejected: Option<serde_json::Value> = if request_line.starts_with("POST ") {
-            serde_json::from_slice(&body).ok()
+            match serde_json::from_slice(&body) {
+                Ok(value) => Some(value),
+                Err(_) => {
+                    return write_error(
+                        &mut client,
+                        "400 Bad Request",
+                        "invalid refresh request JSON",
+                    )
+                    .await;
+                }
+            }
         } else {
             None
         };
```

**File**: `crates/jcode-serverless/src/auth_proxy/persistence.rs` (modified, +8/-6)
```diff
@@ -18,7 +18,9 @@ impl Drop for VaultFile {
     fn drop(&mut self) {
         // Explicitly release the lifetime lock even if a concurrently spawned
         // child briefly inherited the open file description before exec.
-        let _ = self._lock.unlock();
+        if let Err(err) = self._lock.unlock() {
+            eprintln!("auth proxy vault unlock failed: {err}");
+        }
     }
 }
 
@@ -143,11 +145,11 @@ impl TenantSecretVault {
     }
 
     pub(super) fn flush_pending(&self) -> Result<()> {
-        if let Some(file) = &self.persistence {
-            if file.dirty.load(Ordering::Acquire) {
-                let state = self.state.write().unwrap_or_else(|e| e.into_inner());
-                self.persist_state(&state)?;
-            }
+        if let Some(file) = &self.persistence
+            && file.dirty.load(Ordering::Acquire)
+        {
+            let state = self.state.write().unwrap_or_else(|e| e.into_inner());
+            self.persist_state(&state)?;
         }
         Ok(())
     }
```

**File**: `crates/jcode-serverless/src/auth_proxy/routing.rs` (modified, +10/-7)
```diff
@@ -60,13 +60,13 @@ impl TenantSecretVault {
                     .is_some_and(|(new, old)| {
                         new.account_key == old.account_key && new.provider == old.provider
                     });
-            if same_identity && state.import_origins.get(&key) == Some(&origin) {
-                if let (Some(current), Some(secret)) =
+            if same_identity
+                && state.import_origins.get(&key) == Some(&origin)
+                && let (Some(current), Some(secret)) =
                     (state.oauth.get(&key), state.secrets.get(&key))
-                {
-                    *incoming = current.clone();
-                    credentials.insert(slot.clone(), secret.expose().to_string());
-                }
+            {
+                *incoming = current.clone();
+                credentials.insert(slot.clone(), secret.expose().to_string());
             }
             origins.push((key, origin));
         }
@@ -120,7 +120,10 @@ impl TenantSecretVault {
         tenant: &str,
         slot: &str,
     ) -> Option<serde_json::Value> {
-        self.flush_pending().ok()?;
+        if let Err(err) = self.flush_pending() {
+            eprintln!("auth proxy vault flush failed: {err}");
+            return None;
+        }
         let state = self.state.read().unwrap_or_else(|e| e.into_inner());
         if !self.persistence_ready() {
             return None;
```

**File**: `crates/jcode-serverless/src/gateway.rs` (modified, +19/-10)
```diff
@@ -271,6 +271,14 @@ pub fn scan_inflight_checkpoints(storage_root: &std::path::Path) -> Vec<TurnChec
     found
 }
 
+fn operator_setting(name: &str) -> Result<Option<String>> {
+    match jcode_env::var(name) {
+        Ok(value) => Ok(Some(value)),
+        Err(std::env::VarError::NotPresent) => Ok(None),
+        Err(std::env::VarError::NotUnicode(_)) => anyhow::bail!("{name} must be Unicode"),
+    }
+}
+
 fn recovery_enabled(value: Option<&str>) -> bool {
     !value.is_some_and(|value| {
         matches!(
@@ -325,14 +333,14 @@ impl ServerlessGateway {
         // generation still owns live turns. Recovery must then be explicitly
         // disabled to avoid replaying those turns and their tool side effects.
         // Only the operator's process environment controls this startup policy.
-        let recover = std::env::var("JCODE_SERVERLESS_RECOVER_INFLIGHT").ok();
+        let recover = operator_setting("JCODE_SERVERLESS_RECOVER_INFLIGHT")?;
         let recovered = if recovery_enabled(recover.as_deref()) {
             scan_inflight_checkpoints(&storage_root)
         } else {
             Vec::new()
         };
         let mut initial_metrics = GatewayMetrics::new(proxy_endpoint.clone(), storage_root.clone());
-        let idle = idle::Policy::parse(std::env::var("JCODE_SERVERLESS_IDLE_CLOSE_SECS").ok())?;
+        let idle = idle::Policy::parse(operator_setting("JCODE_SERVERLESS_IDLE_CLOSE_SECS")?)?;
         initial_metrics.idle = idle.clone();
         initial_metrics.resumed_on_boot = recovered.len();
         let metrics = Arc::new(StdMutex::new(initial_metrics));
@@ -816,14 +824,15 @@ async fn handle_request(
             .insert(tenant_id.as_key().to_string());
         // Persist cosmetic account metadata (email) so the operator dashboard can
         // display it instead of the opaque tenant ID key.
-        if let Some(ref email) = req.account_email {
-            if let TenantId::Remote(ref id) = tenant_id {
-                let meta_path = storage_root.join("tenants").join(id).join("account.json");
-                if let Some(parent) = meta_path.parent() {
-                    let _ = std::fs::create_dir_all(parent);
-                }
-                let meta = serde_json::json!({ "email": email });
-                let _ = std::fs::write(&meta_path, meta.to_string());
+        if let Some(ref email) = req.account_email
+            && let TenantId::Remote(ref id) = tenant_id
+        {
+            let dir = storage_root.join("tenants").join(id);
+            let meta = serde_json::json!({ "email": email });
+            if let Err(err) = std::fs::create_dir_all(&dir)
+                .and_then(|()| std::fs::write(dir.join("account.json"), meta.to_string()))
+            {
+                eprintln!("gateway could not persist account metadata: {err}");
             }
         }
         let out = serde_json::json!({
```

#### Recent Merged Pull Requests:
- **PR #2660** (closed): Detect Ghostty images inside tmux via bundle id and GHOSTTY env (@ashishbinu)
- **PR #2586** (closed): fix: clear master's clippy wave, recovery_attach visibility, resume test contracts and budget ratchets (@alecuba16)
- **PR #2585** (closed): Persist an ACP origin marker on sessions created via the acp adapter (@alecuba16)
- **PR #2583** (closed): fix: update serverless provider tests to the honored exact model route contract (@alecuba16)
- **PR #2580** (closed): fix(auth-proxy): normalize request framing to block smuggling (@alecuba16)
- **PR #2579** (closed): fix(acp): strip markdown from notice descriptions (@alecuba16)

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

## X. Propagate probe, routing and billing failures without panicking

**RULE**:
When implementing operations in `crates/jcode-app-core/examples/browser_size_probe.rs`, engineers MUST enforce rigorous boundary validation, safe state transitions, and memory/concurrency invariants as established by production defect remediation in 1jehuang/jcode. All inputs crossing module boundaries must be explicitly verified before state persistence.

**WHY**:
Prevents defects observed in production commit `d20775b1`: Propagate probe, routing and billing failures without panicking. Unvalidated execution paths cause runtime exceptions, race conditions, and silent state corruption under concurrent workloads.

**WHEN TO APPLY**:
Subsystems managing Rust data structures, boundary deserialization, API parsing, or resource lifecycles matching `crates/jcode-app-core/examples/browser_size_probe.rs`.

**VERIFIED IMPLEMENTATION PATTERN**:
```rust
// Verified production-grade fix pattern:
fn cpu_ns() -> std::io::Result<u128> {
    Ok(jcode_sys::thread_cpu_time()?.as_nanos())
fn sample(
    values: &[Value],
    iterations: usize,
    count: bool,
) -> std::io::Result<(u128, usize, usize)> {
    let start = cpu_ns()?;
    Ok((cpu_ns()? - start, c.calls as usize, c.bytes as usize))
fn main() -> std::io::Result<()> {
        sample(&values, 10, false)?;
        sample(&values, 10, true)?;
                    sample(&values, iterations, false)?,
                    sample(&values, iterations, true)?,
                let b = sample(&values, iterations, true)?;
                (sample(&values, iterations, false)?, b)
            let old_alloc = sample(&values, 1, false)?;
            let new_alloc = sample(&values, 1, true)?;
    Ok(())
```

**NEGATIVE CONSTRAINT**:
```rust
// Induced defect failure mode:
fn cpu_ns() -> u128 {
    jcode_sys::thread_cpu_time().expect("cpu clock").as_nanos()
fn sample(values: &[Value], iterations: usize, count: bool) -> (u128, usize, usize) {
    let start = cpu_ns();
    (cpu_ns() - start, c.calls as usize, c.bytes as usize)
fn main() {
        sample(&values, 10, false);
        sample(&values, 10, true);
                    sample(&values, iterations, false),
                    sample(&values, iterations, true),
                let b = sample(&values, iterations, true);
                (sample(&values, iterations, false), b)
            let old_alloc = sample(&values, 1, false);
            let new_alloc = sample(&values, 1, true);
```

**VERIFICATION METHOD**:
Automated regression test asserting that input states reproducing defect `d20775b1` are properly handled with clean fallback behavior.


## 3. Application to AI-Builder-Brain Project Construction
- **Applied Blueprints**: `astro-tailwind-v4`, `fullstack-ai-saas`, `universal-native-factory`
- **Regression Shield**: Prevents architectural drift across construction cycles.
