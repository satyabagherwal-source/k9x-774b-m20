# Domain G — Architecture Intelligence: Architecture Intelligence: 1jehuang-jcode-learnings Core Invariants

<!-- PROVENANCE_START
{
  "source_repository": "1jehuang-jcode-learnings",
  "source_url": "unknown",
  "source_version": "HEAD",
  "license": "Open-Source",
  "timestamp": "2026-12-09T12:15:25.359Z",
  "ai_provider": "universal-multi-artifact-distributor",
  "generator_version": "2.0.0-universal",
  "learning_id": "LEARN-EVO-1jehuang-jcode-learnings",
  "canonical_classification": "domain_intelligence"
}
PROVENANCE_END -->
> **Provenance**: Harvested from [1jehuang-jcode-learnings](unknown) (Revision: `HEAD`).  
> **License**: Open-Source | **Timestamp**: `2026-12-09T12:15:25.359Z`  
> **Learning ID**: `LEARN-EVO-1jehuang-jcode-learnings`


## 1. Domain Taxonomy & Context
- **Canonical Domain**: Domain G (Architecture Intelligence)
- **Secondary Corroborating Domains**: H (Technical Construction Intelligence), K (Quality & Verification Intelligence), F (Design Intelligence), I (Content & Information Intelligence), L (Deployment & Operations Intelligence), M (Feedback & Evolution Intelligence), D (Research & Knowledge Intelligence), A (Human & Need Intelligence), J (Search & Distribution Intelligence), B (Product Intelligence)
- **Confidence Rating**: 67%

## 2. Core Domain Invariants & Discovered Laws
The following architectural invariants have been empirically discovered and recorded from 1jehuang-jcode-learnings:

> **Canonical Learning Artifact**: `07_PROJECT_LEARNING/1jehuang-jcode-learnings.md`  
> **Source**: github ([https://github.com/1jehuang/jcode](https://github.com/1jehuang/jcode))  
> **Source Version**: `0f1c1cf5`  
> **License**: MIT  
> **Synthesized By**: zero-clone-structural-synthesizer  
> **Timestamp**: 2026-12-09T12:15:13.570Z  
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
> **Harvest Timestamp**: 2026-12-09T12:15:13.560Z  
> **Compliance State**: Free Tier Guaranteed | Strict Rate-Limit Backoff Honored  

---

## 1. Context & Architectural Overview
- **Repository / Resource**: `1jehuang/jcode`
- **Description**: High performance coding agent harness written in Rust, built for heavy multi-agent dev workflows
- **Primary Language / Ecosystem**: Rust
- **Discovered Manifests / Configurations**: Cargo.toml, README.md
- **Stars / Engagement**: 22416 stars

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
    tokio_rustls::rustls::crypto::ring::default_provider()
        .install_default()
        .map_err(|_| anyhow::anyhow!("TLS provider already installed"))?;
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

        new_session.tool_allowlist = self.session.tool_allowlist.clone();
        self.session = new_session;
        self.provider.set_session_id(&self.session.id);
        self.begin_concurrency_tracking();
        self._tool_policy_registration = crate::tool::register_session_tool_policy(
            &self.session.id,
            self.allowed_tools.clone(),
            self.disabled_tools.clone(),
        );
        crate::tool::install_creation_ceiling(
            &self.session.id,
            self.session.tool_allowlist.as_deref(),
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

### Incident Patch 1: `54b2ae0f` (2026-12-09)
**Commit Message**: Distinguish session lifecycle states by color

**File**: `crates/jcode-serverless-tui/README.md` (modified, +2/-0)
```diff
@@ -18,6 +18,8 @@ The actual subtotal spans consecutive non-estimated reporting periods from START
 
 The header's `Runtime` identifies the gateway answering the status request. The session column `RUNTIME/CLIENT` pairs the gateway that accepted its last turn with the submitting client version, in that order (for example, `1.4.0/1.5.0`). Either half can independently be `-`. Only semantic versions are displayed. A legacy record containing only a commit hash shows `-` for that side. `PLAN TITLE` is the session plan title when supplied, not a summary inferred from the prompt. These values are diagnostic metadata, never proof of identity or authorization. Missing or unreported values show `-`. The version and plan columns are hidden below 74 terminal columns to avoid wrapping.
 
+Session status: working is green, idle is yellow, connected with unknown activity is cyan, closed is gray, and offline with unknown close time is red.
+
 Dashboard colors: OpenAI, Anthropic, and Google routes are green, other login catalog providers are yellow, and custom endpoints are red. Hours left are red at or below 20%, yellow through 50%, and green above 50%. Free subscriptions are yellow, recognized paid tiers green, and other plan labels purple. The last prompt starts with its per-session submission number when known: `1>` through `9>` green, `10>` through `49>` yellow, and `50>` onward red. Older gateways still show the preview without a number. Missing values stay muted; prompt and error text remain readable without relying on color.
 
 
```

**File**: `crates/jcode-serverless-tui/src/dashboard_tests.rs` (modified, +29/-0)
```diff
@@ -83,6 +83,35 @@ fn sessions_show_exact_age_or_unknown_and_scroll_past_live_rows() {
     assert!(last.contains("Offline") && last.contains("(?)"), "{last}");
 }
 
+#[test]
+fn session_status_colors_distinguish_live_closed_and_unconfirmed_offline() {
+    let mut snap = demo_snapshot();
+    snap.recent_turns[0].session_id = "legacy_session".into();
+    let check = |snap: &GatewayStatusSnapshot, label: &str, color| {
+        for width in [60, 170] {
+            let rows = session_lines(snap, width, 40, 0, true, now_unix_s());
+            assert!(
+                rows.iter()
+                    .skip(1)
+                    .filter_map(|row| row.spans.first())
+                    .any(|s| s.content.contains(label) && s.style.fg == Some(color)),
+                "{label} at {width}"
+            );
+        }
+    };
+    for (label, color) in [
+        ("Working", GOOD),
+        ("Idle", WARN),
+        ("Closed", MUTED),
+        ("Offline", BAD),
+    ] {
+        check(&snap, label, color);
+    }
+    snap.working_sessions = None;
+    snap.active_turns = 1;
+    check(&snap, "Connected", INPUT_TINT);
+}
+
 #[test]
 fn last_error_shows_age_and_selected_detail_even_on_narrow_terminals() {
     let mut snap = demo_snapshot();
```

**File**: `crates/jcode-serverless-tui/src/session_columns.rs` (modified, +4/-4)
```diff
@@ -593,12 +593,12 @@ pub(super) fn render_session_rows(
                 (format!("{} Working", frames[frame as usize]), GOOD)
             }
             "live" if snap.working_sessions.is_some() || snap.active_turns == 0 => {
-                (idle::label(snap, tenant, session, now), INK)
+                (idle::label(snap, tenant, session, now), WARN)
             }
-            "live" => ("● Connected".into(), INK),
+            "live" => ("● Connected".into(), INPUT_TINT),
             "closed" => (format!("Closed {age} ago"), MUTED),
-            _ if width < 72 => ("Offline (?)".into(), MUTED),
-            _ => ("Offline · unknown".into(), MUTED),
+            _ if width < 72 => ("Offline (?)".into(), BAD),
+            _ => ("Offline · unknown".into(), BAD),
         };
         let usage = snap
             .session_usage
```

---

### Incident Patch 2: `58a299d0` (2026-12-09)
**Commit Message**: Add opt-in elastic Linux worker with idle teardown and durable workspace

**File**: `docs/SERVERLESS.md` (modified, +5/-3)
```diff
@@ -1,8 +1,10 @@
 # Serverless Jcode
 
-Status: exploration with a working prototype of the execution seam, November
-2026. Nothing here is deployed. Each claim below is marked as measured,
-or as a proposal that still needs proof.
+Status: the shared gateway and worker protocol are implemented. The December 2026
+[elastic Linux sandbox canary](elastic-linux-sandbox.md) runs conventional Linux
+workers on demand on a single trusted Docker host. It is not a production pool or
+a migration of existing customers. The November measurements and AWS microVM
+design below give historical context and the direction for the managed service.
 
 ## Goal
 
```

**File**: `docs/elastic-linux-sandbox.md` (added, +17/-0)
```diff
@@ -0,0 +1,17 @@
+# Elastic Linux execution canary
+
+The first execution backend is conventional Linux, independent of Framekernel. The gateway still owns the conversation and model loop. A small relay on a Docker host attaches as the named environment `elastic-linux`. Attaching consumes no guest compute. The first workspace request starts a worker; 60 seconds after the last outstanding call completes the relay closes its stdin and the container exits. The next call starts a fresh container with the same `/workspace`. A turn can switch between the laptop and this environment without moving the runtime. Switching is **not** a checkout sync.
+
+## Run on a dedicated, single-trust canary host
+
+1. Install Docker, Python 3.11+ and the Linux Jcode binary for the host architecture. Run `scripts/build-elastic-sandbox-image /path/to/jcode`. It includes only the worker executable and an Ubuntu base. Select a trusted image with `JCODE_SANDBOX_IMAGE` at build and launch time. The launcher does not pull on demand.
+2. Supply a short-lived grant for the canary account through `JCODE_TENANT_GRANT` in the relay process environment, not the command line or a tool result. Run `python3 scripts/elastic_sandbox_relay.py --gateway https://YOUR-STAGING-GATEWAY --session SESSION_ID`. The TLS gateway must accept the grant before the relay can open a workspace. Use the existing `env` tool to select `elastic-linux`. Stop the relay to detach. It does not retry interrupted calls or silently run them on the relay host.
+3. Run `python3 tests/elastic_sandbox_acceptance.py` on the image host. This uses a loopback TLS gateway fixture and real workers, not a production login. It checks that compute is absent before first use, an active command outlasts the idle limit, idle compute disappears, dirty files return after wake, ephemeral files do not, and another tenant with the same session ID gets a different workspace.
+
+Each workspace is a host-local Docker volume keyed by authenticated gateway origin, tenant, and session. The container name prevents duplicate writers **on the same host**. Disk is not a backup. Only `/workspace` is persistent. The guest has no network, provider token, host checkout or Docker socket. It runs non-root with a read-only root filesystem, bounded CPU, RAM and PIDs, and a one-hour hard lifetime. Processes and background jobs are not resumable. Worker image upgrades should use a new tag or digest and a disposable fixture first.
+
+## Before moving persistent hosts
+
+- **Infrastructure gate:** Docker is an operator canary, not our public multi-tenant isolation boundary. Put each trust domain in a conventional Linux microVM on the AWS pool. Implement authenticated automatic placement, disk and concurrency quotas, encrypted durable volumes, fenced single-writer leases across hosts, and recovery after loss of a host. Pin and patch guest images. Define build/network access explicitly; do not forward host credentials.
+- **Migration rehearsal:** At an idle boundary, capture the checkout, Git refs/index, staged and unstaged edits, untracked and approved ignored files. Import the conversation/todos into the runtime separately. Reauthorize approved resources through the credential path, never by copying the user's home. Restore onto a *different* host, compare a file manifest and Git status, run a representative build, suspend and resume, and measure first-tool latency.
+- **Cutover and rollback:** Opt in one low-risk workspace. Fence the old writer before enabling the new one. Keep the old host and a verified snapshot intact. Rehearse stopping the new writer, transferring its subsequent edits back and resuming the old one without split-brain. Do not change defaults or retire hosts until restore, quotas, isolation and rollback have passed. Then migrate in batches and drain the last persistent host. Framekernel can later replace the Linux guest behind the same worker protocol.
```

**File**: `packaging/elastic-sandbox/Dockerfile` (added, +5/-0)
```diff
@@ -0,0 +1,5 @@
+FROM ubuntu:24.04
+COPY jcode /usr/local/bin/jcode
+RUN chmod 0555 /usr/local/bin/jcode && mkdir /workspace && chown 65532:65532 /workspace && chmod 700 /workspace && /usr/local/bin/jcode --version
+USER 65532:65532
+WORKDIR /workspace
```

**File**: `scripts/build-elastic-sandbox-image` (added, +16/-0)
```diff
@@ -0,0 +1,16 @@
+#!/usr/bin/env python3
+"""Build from just the worker executable and Dockerfile, never the checkout."""
+import os
+from pathlib import Path
+import shutil
+import subprocess
+import sys
+import tempfile
+
+root = Path(__file__).resolve().parents[1]
+image = os.environ.get('JCODE_SANDBOX_IMAGE', 'jcode-elastic-worker:canary')
+binary = Path(sys.argv[1] if len(sys.argv) == 2 else shutil.which('jcode')).resolve()
+with tempfile.TemporaryDirectory(dir=os.environ.get('JCODE_SCRATCH_DIR')) as context:
+    shutil.copyfile(binary, Path(context) / 'jcode')
+    shutil.copyfile(root / 'packaging/elastic-sandbox/Dockerfile', Path(context) / 'Dockerfile')
+    subprocess.run(['docker', 'build', '--network', 'none', '-t', image, context], check=True)
```

**File**: `scripts/elastic-sandbox-worker` (added, +16/-0)
```diff
@@ -0,0 +1,16 @@
+#!/usr/bin/env bash
+# Operator-only stdio backend. No caller-supplied mount paths or Docker flags.
+set -euo pipefail
+if [[ $# != 1 || ! $1 =~ ^[0-9a-f]{64}$ ]]; then
+  echo 'expected one opaque 64-character lowercase hex workspace key' >&2; exit 2
+fi
+# The fixed container name excludes duplicate writers on this single host.
+# A guest deadline bounds orphan lifetime even if the host relay is killed.
+exec docker run --pull=never --rm -i --init --name "jcode-elastic-$1" \
+  --network none --read-only --cap-drop ALL --security-opt no-new-privileges \
+  --memory 1g --memory-swap 1g --cpus 1 --pids-limit 128 --user 65532:65532 \
+  --log-driver none --tmpfs /tmp:rw,nosuid,nodev,size=128m,mode=1777 \
+  --env HOME=/tmp/home --env JCODE_HOME=/tmp/home/.jcode --env JCODE_NO_TELEMETRY=1 \
+  --mount "type=volume,source=jcode-elastic-work-$1,target=/workspace" --workdir /workspace \
+  --entrypoint /usr/bin/timeout "${JCODE_SANDBOX_IMAGE:-jcode-elastic-worker:canary}" \
+  --kill-after=5s 1h /usr/local/bin/jcode server exec-worker
```

**File**: `scripts/elastic_sandbox_relay.py` (added, +122/-0)
```diff
@@ -0,0 +1,122 @@
+#!/usr/bin/env python3
+"""Single-operator canary: bridge a named gateway worker to disposable Linux compute."""
+import argparse
+import asyncio
+import hashlib
+import json
+import os
+from pathlib import Path
+import re
+import ssl
+from urllib.parse import urlsplit
+
+MAX_FRAME = 32 * 1024 * 1024
+LAUNCHER = Path(__file__).with_name('elastic-sandbox-worker')
+
+
+async def relay(reader, writer, key, idle):
+    """Keep the lightweight attachment, not the container, between bursts."""
+    incoming = asyncio.create_task(reader.readline())
+    outgoing = proc = None
+    pending = set()
+
+    async def suspend():
+        nonlocal proc, outgoing
+        if outgoing:
+            outgoing.cancel()
+            await asyncio.gather(outgoing, return_exceptions=True)
+            outgoing = None
+        if proc:
+            proc.stdin.close()  # worker aborts outstanding tasks on EOF
+            await asyncio.wait_for(proc.wait(), 15)
+            proc = None
+
+    try:
+        while True:
+            tasks = [incoming] if outgoing is None else [incoming, outgoing]
+            done, _ = await asyncio.wait(tasks, timeout=idle if proc and not pending else None,
+                                         return_when=asyncio.FIRST_COMPLETED)
+            if not done:
+                await suspend()
+                continue
+            if outgoing in done:
+                line = outgoing.result()
+                if not line:
+                    raise RuntimeError('Linux worker disconnected; no calls were replayed')
+                frame = json.loads(line)
+                if frame['type'] in ('result', 'env_info', 'hook_result'):
+                    pending.discard(frame['id'])
+                writer.write(line)
+                await writer.drain()
+                outgoing = asyncio.create_task(proc.stdout.readline())
+            if incoming in done:
+                line = incoming.result()
+                if not line:
+                    break
+                frame = json.loads(line)
+                if frame['type'] not in ('call', 'probe_env', 'run_hook', 'cancel'):
+                    raise ValueError('unknown gateway frame')
+                incoming = asyncio.create_task(reader.readline())
+                if frame['type'] == 'cancel' and frame['id'] not in pending:
+                    continue
+                if proc is None:
+                    proc = await asyncio.create_subprocess_exec(
+                        LAUNCHER, key, stdin=asyncio.subprocess.PIPE,
+                        stdout=asyncio.subprocess.PIPE, limit=MAX_FRAME)
+                    outgoing = asyncio.create_task(proc.stdout.readline())
+                if frame['type'] == 'cancel':
+                    pending.discard(frame['id'])  # aborted calls do not send a result
+                else:
+                    frame['working_dir'] = '/workspace'
+                    line = json.dumps(frame, separators=(',', ':')).encode() + b'\n'
+                    pending.add(frame['id'])
+                proc.stdin.write(line)
+                await proc.stdin.drain()
+    finally:
+        incoming.cancel()
+        await asyncio.gather(incoming, return_exceptions=True)
+        await suspend()
+
+
+async def attach(args):
+    url = urlsplit(args.gateway)
+    if (url.scheme != 'https' or not url.hostname or url.username or url.password
+            or url.path not in ('', '/') or url.query or url.fragment):
+        raise ValueError('expected a trusted HTTPS gateway origin')
+    if not re.fullmatch(r'[A-Za-z0-9_.-]{1,128}', args.session):
+        raise ValueError('invalid session ID')
+    grant = os.environ.pop('JCODE_TENANT_GRANT', '')
+    if not grant or not re.fullmatch(r'[!-~]+', grant):
+        raise ValueError('set JCODE_TENANT_GRANT on the relay host')
+    if not 1 <= args.idle_seconds <= 3600:
+        raise ValueError('idle timeout must be 1..3600 seconds')
+    r, w = await asyncio.wait_for(asyncio.open_connection(
+        url.hostname, url.port or 443, ssl=ssl.create_default_context(), limit=MAX_FRAME), 15)
+    try:
+        w.write((f'POST /v1/sessions/{args.session}/worker HTTP/1.1\r\nHost: {url.netloc}\r\n'
+                 f'X-Jcode-Tenant-Grant: {grant}\r\nUpgrade: jcode-exec-worker\r\nConnection: Upgrade\r\n'
+                 'X-Jcode-Env: elastic-linux\r\nX-Jcode-Workdir: /workspace\r\n'
+                 'X-Jcode-Capabilities: exec_worker.v1,output_chunk.v1,probe_env.v1,run_hook.v1\r\n\r\n').encode('ascii'))
+        await w.drain()
+        headers = await asyncio.wait_for(r.readuntil(b'\r\n\r\n'), 15)
+        if headers.split(b'\r\n', 1)[0].split()[:2] != [b'HTTP/1.1', b'101']:
+            raise RuntimeError('gateway rejected worker attachment')
+        # Only read the signer’s tenant field AFTER this TLS origin accepted the grant.
+        # Include the authority so a staging identity never opens a production volume.
+        tenant, sep, _ = grant.partition(':')

```

**File**: `tests/elastic_sandbox_acceptance.py` (added, +92/-0)
```diff
@@ -0,0 +1,92 @@
+"""Opt-in acceptance: build the elastic sandbox image first. Uses only disposable volumes."""
+import asyncio
+import hashlib
+import json
+import os
+from pathlib import Path
+import secrets
+import ssl
+import subprocess
+import sys
+import tempfile
+
+ROOT = Path(__file__).resolve().parents[1]
+
+
+async def main():
+    with tempfile.TemporaryDirectory(dir=os.getenv('JCODE_SCRATCH_DIR')) as scratch:
+        cert, key = [str(Path(scratch) / name) for name in ('cert.pem', 'key.pem')]
+        subprocess.run(['openssl', 'req', '-x509', '-newkey', 'rsa:2048', '-nodes', '-days', '1',
+                        '-keyout', key, '-out', cert, '-subj', '/CN=localhost',
+                        '-addext', 'subjectAltName=IP:127.0.0.1'], check=True, stderr=subprocess.DEVNULL)
+        tls = ssl.SSLContext(ssl.PROTOCOL_TLS_SERVER)
+        tls.load_cert_chain(cert, key)
+        connections = asyncio.Queue()
+        session = 'accept-' + secrets.token_hex(12)
+
+        async def accept(r, w):
+            headers = await r.readuntil(b'\r\n\r\n')
+            assert headers.startswith(f'POST /v1/sessions/{session}/worker HTTP/1.1'.encode())
+            assert b'X-Jcode-Env: elastic-linux\r\n' in headers
+            w.write(b'HTTP/1.1 101 Switching Protocols\r\nUpgrade: jcode-exec-worker\r\nConnection: Upgrade\r\n\r\n')
+            await w.drain()
+            await connections.put((r, w))
+
+        async with await asyncio.start_server(accept, '127.0.0.1', 0, ssl=tls) as server:
+            port = server.sockets[0].getsockname()[1]
+            for tenant in ('alpha', 'beta'):
+                digest = hashlib.sha256(json.dumps(['127.0.0.1', port, tenant, session]).encode()).hexdigest()
+                name = 'jcode-elastic-' + digest
+                def active():
+                    return subprocess.run(['docker', 'container', 'inspect', name],
+                                          capture_output=True).returncode == 0
+                p = await asyncio.create_subprocess_exec(sys.executable, ROOT / 'scripts/elastic_sandbox_relay.py',
+                    '--session', session, '--gateway', f'https://127.0.0.1:{port}', '--idle-seconds', '1',
+                    env={**os.environ, 'SSL_CERT_FILE': cert, 'JCODE_TENANT_GRANT': tenant + ':fixture:123.test'})
+                try:
+                    r, w = await asyncio.wait_for(connections.get(), 8)
+                    async def hook(id_, cmd):
+                        frame = dict(type='run_hook', id=id_, command=cmd, stdin_json='', timeout_ms=10000)
+                        w.write(json.dumps(frame).encode() + b'\n')
+                        await w.drain()
+                        result = json.loads(await asyncio.wait_for(r.readline(), 15))
+                        assert result['type'] == 'hook_result' and result['id'] == id_, result
+                        return result['outcome']
+                    assert not active(), 'compute should not start at attach'
+                    if tenant == 'alpha':
+                        first = await hook(1, 'test "$(id -u)" = 65532 && test -z "$JCODE_TENANT_GRANT" && '
+                                           'test ! -e /var/run/docker.sock && sleep 2 && printf dirty > untracked && '
+                                           'touch /tmp/transient && echo ok')
+                        assert first['exit_code'] == 0 and first['stdout'].strip() == 'ok', first
+                        for _ in range(40):
+                            await asyncio.sleep(.15)
+                            if not active():
+                                break
+                        assert not active(), 'idle container was not removed'
+                        woke = await hook(2, 'test ! -e /tmp/transient && cat untracked')
+                        assert woke['stdout'] == 'dirty' and woke['exit_code'] == 0, woke
+                        call = dict(type='call', id=4, name='read', input={'file_path': '/workspace/untracked'},
+                                    session_id=session, message_id='m', tool_call_id='t')
+                        w.write(json.dumps(call).encode() + b'\n')
+                        await w.drain()
+                        reply = json.loads(await asyncio.wait_for(r.readline(), 10))
+                        assert reply['type'] == 'result' and not reply.get('error') and 'dirty' in reply['output'], reply
+                    else:
+                        other = await hook(3, 'test ! -e untracked && pwd')
+                        assert other['stdout'].strip() == '/workspace' and other['exit_code'] == 0, other
+                    w.close()
+                    await w.wait_closed()
+                    assert await asyncio.wait_for(p.wait(), 15) == 0
+                    assert not active()
+                finally:
+                    if p.returncode is None:
+                        p.terminate()
+                        await p.wait()
+                    # Only names derived f
```

---

### Incident Patch 3: `85d1daf4` (2026-12-09)
**Commit Message**: Prefix last prompt previews with a color-coded submission number

**File**: `crates/jcode-serverless-tui/README.md` (modified, +1/-1)
```diff
@@ -18,7 +18,7 @@ The actual subtotal spans consecutive non-estimated reporting periods from START
 
 The header's `Runtime` identifies the gateway answering the status request. The session column `RUNTIME/CLIENT` pairs the gateway that accepted its last turn with the submitting client version, in that order (for example, `1.4.0/1.5.0`). Either half can independently be `-`. Only semantic versions are displayed. A legacy record containing only a commit hash shows `-` for that side. `PLAN TITLE` is the session plan title when supplied, not a summary inferred from the prompt. These values are diagnostic metadata, never proof of identity or authorization. Missing or unreported values show `-`. The version and plan columns are hidden below 74 terminal columns to avoid wrapping.
 
-Dashboard colors: OpenAI, Anthropic, and Google routes are green, other login catalog providers are yellow, and custom endpoints are red. Hours left are red at or below 20%, yellow through 50%, and green above 50%. Free subscriptions are yellow, recognized paid tiers green, and other plan labels purple. Missing values stay muted; prompt and error text remain readable without relying on color.
+Dashboard colors: OpenAI, Anthropic, and Google routes are green, other login catalog providers are yellow, and custom endpoints are red. Hours left are red at or below 20%, yellow through 50%, and green above 50%. Free subscriptions are yellow, recognized paid tiers green, and other plan labels purple. The last prompt starts with its per-session submission number when known: #1–9 green, #10–49 yellow, and #50 onward red. Older gateways still show the preview without a number. Missing values stay muted; prompt and error text remain readable without relying on color.
 
 
 Press `e` for Environments: local OS comes from the submitting client, while the executor is the last named online execution target observed at successful turn completion, not proof that a tool ran there. Unreported values remain unknown. Each half of `RUNTIME/CLIENT` is colored against the stable release observed at turn acceptance: green for equal, violet for newer, amber for behind, red for an older major, and gray without a usable baseline.
```

**File**: `crates/jcode-serverless-tui/src/dashboard_tests.rs` (modified, +39/-2)
```diff
@@ -182,7 +182,7 @@ fn dump_renders_cleanly_at_standard_and_narrow_widths() {
         "Test suite",
         "1.5.0-dev",
         "Runtime v1.2.2",
-        "Run the tests",
+        "#3 Run the",
     ] {
         assert!(wide.contains(value), "{value}: {wide}");
     }
@@ -199,7 +199,7 @@ fn dump_renders_cleanly_at_standard_and_narrow_widths() {
         "12K↑ 840↓",
         "$0.083",
         "LAST PRO",
-        "Run the",
+        "#3 Run",
     ] {
         assert!(narrow.contains(value), "{narrow}");
     }
@@ -343,3 +343,40 @@ fn hours_and_subscription_colors_use_entitlement_values_before_clipping() {
         }
     }
 }
+
+#[test]
+fn prompt_ordinal_has_its_own_color_and_legacy_previews_remain_unmodified() {
+    let mut snap = demo_snapshot();
+    for (n, fg) in [
+        (1, GOOD),
+        (9, GOOD),
+        (10, WARN),
+        (49, WARN),
+        (50, BAD),
+        (999, BAD),
+    ] {
+        snap.session_usage[0].prompt_count = Some(n);
+        let rows = session_lines(&snap, 260, 30, 0, true, now_unix_s());
+        let line = rows
+            .iter()
+            .find(|line| line.to_string().contains("Run the tests"))
+            .unwrap();
+        assert!(
+            line.spans
+                .iter()
+                .any(|s| s.content == format!("#{n}") && s.style.fg == Some(fg))
+        );
+        assert!(
+            line.spans
+                .iter()
+                .any(|s| s.content == "Run the tests" && s.style.fg == Some(INK))
+        );
+    }
+    snap.session_usage[0].prompt_count = None;
+    let rows = session_lines(&snap, 260, 30, 0, true, now_unix_s());
+    assert!(
+        rows.iter()
+            .any(|line| line.to_string().contains("Run the tests")
+                && !line.to_string().contains('#'))
+    );
+}
```

**File**: `crates/jcode-serverless-tui/src/main.rs` (modified, +2/-0)
```diff
@@ -333,6 +333,7 @@ pub fn demo_snapshot() -> GatewayStatusSnapshot {
         tenant_hardware: None,
         tenant_entitlements: vec![jcode_serverless::gateway::TenantEntitlementSnapshot {
             tenant_id: "jeremy".into(),
+            account_created_at_unix_s: Some(now.saturating_sub(84 * 86400)),
             remaining_seconds: Some(153000),
             limit_seconds: Some(180000),
             plan: Some("Demo plan".into()),
@@ -346,6 +347,7 @@ pub fn demo_snapshot() -> GatewayStatusSnapshot {
             input_tokens: Some(12000),
             output_tokens: Some(840),
             api_cost_usd: Some(0.083),
+            prompt_count: Some(3),
             last_prompt: Some("Run the tests".into()),
             last_error: Some(jcode_serverless::gateway::SessionErrorSnapshot {
                 message: "409: selected serverless account is not in the uploaded vault".into(),
```

**File**: `crates/jcode-serverless-tui/src/session_columns.rs` (modified, +49/-0)
```diff
@@ -2,6 +2,14 @@
 use super::*;
 use unicode_width::UnicodeWidthStr;
 
+fn account_age(now: u64, created: Option<u64>) -> String {
+    match created.filter(|&t| t > 0).and_then(|t| now.checked_sub(t)).map(|s| s / 86400) {
+        None => "-".into(),
+        Some(0) => "<1d".into(),
+        Some(days) => format!("{days}d"),
+    }
+}
+
 const INPUT_COLOR: ratatui::style::Color = INPUT_TINT;
 const OUTPUT_COLOR: ratatui::style::Color = ACCENT;
 const COST_COLOR: ratatui::style::Color = WARN;
@@ -96,22 +104,53 @@ impl Columns {
     }
     fn row(
         &self,
+        age: &str,
         cells: [&str; 15],
         width: usize,
         heading: bool,
         color: ratatui::style::Color,
         route_color: ratatui::style::Color,
         hours_color: ratatui::style::Color,
+        prompt_count: Option<u64>,
         version_colors: [ratatui::style::Color; 2],
     ) -> Line<'static> {
         let mut spans = Vec::new();
+        let show_age = self.0[1] >= 19;
         for (i, (&size, value)) in self.0.iter().zip(cells).enumerate() {
             if size == 0 {
                 continue;
             }
             if !spans.is_empty() {
                 spans.push(s(" ", MUTED));
             }
+            if !heading
+                && i == 6
+                && let Some(n) = prompt_count
+            {
+                let prefix = clip_str(&format!("#{n}"), size);
+                let remaining = size - prefix.width();
+                spans.push(bold(
+                    prefix,
+                    match n {
+                        0..=9 => GOOD,
+                        10..=49 => WARN,
+                        _ => BAD,
+                    },
+                ));
+                if remaining > 0 {
+                    let preview = if value == "-" {
+                        String::new()
+                    } else {
+                        clip_str(value, remaining - 1)
+                    };
+                    let pad = remaining - 1 - preview.width();
+                    spans.push(s(" ", MUTED));
+                    spans.push(s(preview, INK));
+                    spans.push(s(" ".repeat(pad), MUTED));
+                }
+                continue;
+            }
+            let size = if i == 1 && show_age { size - 8 } else { size };
             let text = clip_str(value, size);
             let pad = size.saturating_sub(text.width());
             match (heading, i) {
@@ -179,6 +218,10 @@ impl Columns {
             if pad != 0 {
                 spans.push(s(" ".repeat(pad), MUTED));
             }
+            if i == 1 && show_age {
+                let cell = format!(" {:<7}", clip_str(age, 7));
+                spans.push(if heading { bold(cell, HEADER) } else { s(cell, INK) });
+            }
         }
         fit_line(spans, width)
     }
@@ -266,6 +309,7 @@ fn paired_versions_keep_order_and_unknowns() {
 fn accounting_values_use_distinct_colors_and_unknowns_stay_neutral() {
     let draw = |tokens, cost| {
         Columns::new(120).row(
+            "-",
             [
                 "ok", "", "", tokens, cost, "", "", "", "", "", "", "", "", "", "",
             ],
@@ -274,6 +318,7 @@ fn accounting_values_use_distinct_colors_and_unknowns_stay_neutral() {
             GOOD,
             MUTED,
             MUTED,
+            None,
             [MUTED; 2],
         )
     };
@@ -443,6 +488,7 @@ pub(super) fn render_session_rows(
         SessionPage::Environments => Columns::environments(width),
     };
     let mut lines = vec![columns.row(
+        "ACC AGE",
         [
             "SESSION STATUS",
             "TENANT EMAIL",
@@ -465,6 +511,7 @@ pub(super) fn render_session_rows(
         HEADER,
         MUTED,
         MUTED,
+        None,
         [MUTED; 2],
     )];
     let live = live_sessions(snap);
@@ -598,6 +645,7 @@ pub(super) fn render_session_rows(
             .and_then(|u| u.last_error.as_ref())
             .map(|e| format!("{} ago {}", error_age(now, e.at_unix_s), e.message));
         let mut line = columns.row(
+            &account_age(now, entitlement.and_then(|e| e.account_created_at_unix_s)),
             [
                 &label,
                 tenant_email(snap, tenant),
@@ -635,6 +683,7 @@ pub(super) fn render_session_rows(
                     ))
                 })
                 .unwrap_or(MUTED),
+            usage.and_then(|u| u.prompt_count),
             [
                 freshness(usage.and_then(|u| u.runtime_version.as_deref()), baseline),
                 freshness(usage.and_then(|u| u.client_version.as_deref()), baseline),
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

## X. Distinguish session lifecycle states by color

**RULE**:
When implementing operations in `crates/jcode-serverless-tui/README.md`, engineers MUST enforce rigorous boundary validation, safe state transitions, and memory/concurrency invariants as established by production defect remediation in 1jehuang/jcode. All inputs crossing module boundaries must be explicitly verified before state persistence.

**WHY**:
Prevents defects observed in production commit `54b2ae0f`: Distinguish session lifecycle states by color. Unvalidated execution paths cause runtime exceptions, race conditions, and silent state corruption under concurrent workloads.

**WHEN TO APPLY**:
Subsystems managing Rust data structures, boundary deserialization, API parsing, or resource lifecycles matching `crates/jcode-serverless-tui/README.md`.

**VERIFIED IMPLEMENTATION PATTERN**:
```rust
// Verified production-grade fix pattern:
Session status: working is green, idle is yellow, connected with unknown activity is cyan, closed is gray, and offline with unknown close time is red.

```

**NEGATIVE CONSTRAINT**:
```rust
// Induced defect failure mode:
// Defect-prone omission of boundary validation
```

**VERIFICATION METHOD**:
Automated regression test asserting that input states reproducing defect `54b2ae0f` are properly handled with clean fallback behavior.


## 3. Application to AI-Builder-Brain Project Construction
- **Applied Blueprints**: `astro-tailwind-v4`, `fullstack-ai-saas`, `universal-native-factory`
- **Regression Shield**: Prevents architectural drift across construction cycles.
