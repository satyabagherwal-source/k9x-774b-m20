# Domain H — Technical Construction Intelligence: Technical Construction Intelligence: 1jehuang-jcode-learnings Core Invariants

<!-- PROVENANCE_START
{
  "source_repository": "1jehuang-jcode-learnings",
  "source_url": "unknown",
  "source_version": "HEAD",
  "license": "Open-Source",
  "timestamp": "2026-12-13T14:05:10.861Z",
  "ai_provider": "universal-multi-artifact-distributor",
  "generator_version": "2.0.0-universal",
  "learning_id": "LEARN-EVO-1jehuang-jcode-learnings",
  "canonical_classification": "domain_intelligence"
}
PROVENANCE_END -->
> **Provenance**: Harvested from [1jehuang-jcode-learnings](unknown) (Revision: `HEAD`).  
> **License**: Open-Source | **Timestamp**: `2026-12-13T14:05:10.861Z`  
> **Learning ID**: `LEARN-EVO-1jehuang-jcode-learnings`


## 1. Domain Taxonomy & Context
- **Canonical Domain**: Domain H (Technical Construction Intelligence)
- **Secondary Corroborating Domains**: G (Architecture Intelligence), K (Quality & Verification Intelligence), I (Content & Information Intelligence), M (Feedback & Evolution Intelligence), A (Human & Need Intelligence), D (Research & Knowledge Intelligence), J (Search & Distribution Intelligence), F (Design Intelligence), B (Product Intelligence)
- **Confidence Rating**: 62%

## 2. Core Domain Invariants & Discovered Laws
The following architectural invariants have been empirically discovered and recorded from 1jehuang-jcode-learnings:

> **Canonical Learning Artifact**: `07_PROJECT_LEARNING/1jehuang-jcode-learnings.md`  
> **Source**: github ([https://github.com/1jehuang/jcode](https://github.com/1jehuang/jcode))  
> **Source Version**: `67932a83`  
> **License**: MIT  
> **Synthesized By**: zero-clone-structural-synthesizer  
> **Timestamp**: 2026-12-13T14:04:58.876Z  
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
> **Harvest Timestamp**: 2026-12-13T14:04:58.868Z  
> **Compliance State**: Free Tier Guaranteed | Strict Rate-Limit Backoff Honored  

---

## 1. Context & Architectural Overview
- **Repository / Resource**: `1jehuang/jcode`
- **Description**: High performance coding agent harness written in Rust, built for heavy multi-agent dev workflows
- **Primary Language / Ecosystem**: Rust
- **Discovered Manifests / Configurations**: Cargo.toml, README.md
- **Stars / Engagement**: 22557 stars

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

### Core Architecture Module: `crates/jcode-app-core/examples/serverless_deploy_probe.rs`
```
#[tokio::main]
async fn main() -> anyhow::Result<()> {
    let url = std::env::args()
        .nth(1)
        .ok_or_else(|| anyhow::anyhow!("gateway URL required"))?;
    let exchange =
        jcode_app_core::serverless_client::bootstrap_serverless_tui_env(&url, "anthropic").await?;
    println!(
        "Authenticated exchange succeeded, imported {} credential slots",
        exchange.imported_providers
    );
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
    pub(crate) async fn gateway_continuation_history(&mut self) -> Vec<Message> {
        let compaction = self.registry.compaction();
        let mut manager = compaction.write().await;
        manager.messages_for_api_with(self.session.provider_messages())
    }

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

    // A relay summary request would execute another hosted agent turn. Use
    // the same thresholds, but build a synchronous local checkpoint instead.
    pub(super) fn preflight_relay_context(&mut self) {
        let compaction = self.registry.compaction();
        let due = {
            let Ok(manager) = compaction.try_read() else {
                return;
            };
            let history = self.session.provider_messages();
            manager.should_compact_with(history)
                || manager.hard_context_usage_with(history) >= crate::compaction::CRITICAL_THRESHOLD
        };
        if due {
            self.checkpoint_relay("threshold");
        }
    }

    // The gateway may have executed tools before rejecting the next inference.
    // Prepare the next continuation, never replay the failed turn here.
    pub(super) fn checkpoint_relay_error(&mut self, message: &str) {
        if self.provider.name() == "serverless" && Self::is_context_limit_error(message) {
            self.checkpoint_relay("context rejection");
        }
    }

    fn checkpoint_relay(&mut self, reason: &str) {
        let (notice, _) = self.request_manual_compaction();
        logging::info(&format!("Serverless checkpoint ({reason}): {notice}"));
    }

    pub fn request_manual_compaction(&mut self) -> (String, bool) {
        if self.provider.name() == "serverless" {
            // A summary request through this relay would start another real
            // agent turn. Use a local checkpoint instead, including when the
            // deployed gateway is too old to recover from overflow itself.
            let compaction = self.registry.compaction();
            let Ok(mut manager) = compaction.try_write() else {
                return ("Compaction is busy. Try again shortly.".into(), false);
            };
            let dropped = match manager.hard_compact_with(self.session.provider_messages()) {
                Ok(count) => count,
                Err(reason) => return (format!("Cannot compact: {reason}"), false),
            };
            self.sync_session_compaction_state_from_manager(&manager);
            drop(manager);
            self.note_compaction_applied();
            self.persist_session_best_effort("manual serverless compaction");
            return (
                format!("Compacted {dropped} earlier messages locally. Full transcript retained."),
                true,
            );
        }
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

### Incident Patch 1: `67932a83` (2026-12-13)
**Commit Message**: Checkpoint serverless relay history at context thresholds and on overflow without replaying tools

**File**: `crates/jcode-app-core/src/agent/compaction.rs` (modified, +33/-1)
```diff
@@ -58,6 +58,36 @@ impl Agent {
         event
     }
 
+    // A relay summary request would execute another hosted agent turn. Use
+    // the same thresholds, but build a synchronous local checkpoint instead.
+    pub(super) fn preflight_relay_context(&mut self) {
+        let compaction = self.registry.compaction();
+        let due = {
+            let Ok(manager) = compaction.try_read() else {
+                return;
+            };
+            let history = self.session.provider_messages();
+            manager.should_compact_with(history)
+                || manager.hard_context_usage_with(history) >= crate::compaction::CRITICAL_THRESHOLD
+        };
+        if due {
+            self.checkpoint_relay("threshold");
+        }
+    }
+
+    // The gateway may have executed tools before rejecting the next inference.
+    // Prepare the next continuation, never replay the failed turn here.
+    pub(super) fn checkpoint_relay_error(&mut self, message: &str) {
+        if self.provider.name() == "serverless" && Self::is_context_limit_error(message) {
+            self.checkpoint_relay("context rejection");
+        }
+    }
+
+    fn checkpoint_relay(&mut self, reason: &str) {
+        let (notice, _) = self.request_manual_compaction();
+        logging::info(&format!("Serverless checkpoint ({reason}): {notice}"));
+    }
+
     pub fn request_manual_compaction(&mut self) -> (String, bool) {
         if self.provider.name() == "serverless" {
             // A summary request through this relay would start another real
@@ -408,7 +438,9 @@ impl Agent {
         cache_read_input_tokens: Option<u64>,
         cache_creation_input_tokens: Option<u64>,
     ) {
-        if !self.provider.uses_jcode_compaction() || input_tokens == 0 {
+        if input_tokens == 0
+            || (!self.provider.uses_jcode_compaction() && self.provider.name() != "serverless")
+        {
             return;
         }
         let observed = self.effective_context_tokens_from_usage(
```

**File**: `crates/jcode-app-core/src/agent/stream_request_preparation.rs` (modified, +1/-0)
```diff
@@ -7,6 +7,7 @@ impl Agent {
     /// visible user input, never harness reminders or a synthesized inference prompt.
     pub(in crate::agent) fn native_agent_messages(&mut self) -> Vec<Message> {
         if self.provider.name() == "serverless" {
+            self.preflight_relay_context();
             // Send the active native history, including any restored summary.
             // The gateway reconciles this prefix with its own tool rounds.
             let (messages, _) = self.messages_for_provider();
```

**File**: `crates/jcode-app-core/src/agent/turn_loops.rs` (modified, +9/-2)
```diff
@@ -211,7 +211,10 @@ impl Agent {
             self.sync_bound_account_route();
             let mut stream = match completion {
                 Ok(stream) => stream,
-                Err(e) if self.provider.owns_agent_loop() => return Err(e),
+                Err(e) if self.provider.owns_agent_loop() => {
+                    self.checkpoint_relay_error(&crate::util::format_error_chain(&e));
+                    return Err(e);
+                }
                 Err(e) => {
                     let err_chain = crate::util::format_error_chain(&e);
                     if self.try_auto_compact_after_context_limit(&err_chain) {
@@ -315,7 +318,10 @@ impl Agent {
             while let Some(event) = stream.next().await {
                 let event = match event {
                     Ok(event) => event,
-                    Err(e) if self.provider.owns_agent_loop() => return Err(e),
+                    Err(e) if self.provider.owns_agent_loop() => {
+                        self.checkpoint_relay_error(&crate::util::format_error_chain(&e));
+                        return Err(e);
+                    }
                     Err(e) => {
                         let err_str = crate::util::format_error_chain(&e);
                         usage_recorder.finish();
@@ -843,6 +849,7 @@ impl Agent {
                             eprintln!("[trace] stream_error {}", message);
                         }
                         usage_recorder.finish();
+                        self.checkpoint_relay_error(&message);
                         if self.try_auto_compact_after_context_limit(&message) {
                             log_agent_provider_stream_lifecycle(
                                 logging::LogLevel::Warn,
```

**File**: `crates/jcode-app-core/src/agent/turn_streaming_mpsc.rs` (modified, +6/-1)
```diff
@@ -235,7 +235,10 @@ impl Agent {
                             self.sync_bound_account_route();
                             match result {
                                 Ok(stream) => break stream,
-                                Err(e) if self.provider.owns_agent_loop() => return Err(e),
+                                Err(e) if self.provider.owns_agent_loop() => {
+                                    self.checkpoint_relay_error(&crate::util::format_error_chain(&e));
+                                    return Err(e);
+                                }
                                 Err(e) => {
                                     let err_chain = crate::util::format_error_chain(&e);
                                     if self.try_auto_compact_after_context_limit(&err_chain) {
@@ -461,6 +464,7 @@ impl Agent {
                     Ok(event) => event,
                     Err(e) if self.provider.owns_agent_loop() => {
                         usage_recorder.finish();
+                        self.checkpoint_relay_error(&crate::util::format_error_chain(&e));
                         return Err(e);
                     }
                     Err(e) => {
@@ -1147,6 +1151,7 @@ impl Agent {
                         retry_after_secs,
                     } => {
                         usage_recorder.finish();
+                        self.checkpoint_relay_error(&message);
                         if self.try_auto_compact_after_context_limit(&message) {
                             log_agent_provider_stream_lifecycle(
                                 logging::LogLevel::Warn,
```

**File**: `crates/jcode-app-core/src/agent_tests/native_agent_route.rs` (modified, +49/-0)
```diff
@@ -160,6 +160,7 @@ async fn native_acp_agent_errors_do_not_replay_tasks() {
 
 #[derive(Default)]
 struct ServerlessRelayProvider {
+    overflow: bool,
     requests: Mutex<Vec<(Vec<Message>, String)>>,
 }
 
@@ -189,6 +190,11 @@ impl Provider for ServerlessRelayProvider {
             .lock()
             .unwrap()
             .push((messages.to_vec(), system.to_string()));
+        if self.overflow {
+            anyhow::bail!(
+                "turn failed (502 Bad Gateway): prompt is too long: 1514615 tokens > 1000000 maximum"
+            );
+        }
         Ok(Box::pin(futures::stream::iter([
             Ok(StreamEvent::TextDelta("relay final answer".into())),
             Ok(StreamEvent::MessageEnd {
@@ -198,6 +204,49 @@ impl Provider for ServerlessRelayProvider {
     }
 }
 
+#[tokio::test]
+async fn serverless_relay_checkpoints_usage_and_rejections_without_replay() {
+    let _sandbox = crate::auth::test_sandbox::AuthTestSandbox::new().unwrap();
+    for streaming in [false, true] {
+        for overflow in [false, true] {
+            let provider = Arc::new(ServerlessRelayProvider {
+                overflow,
+                ..Default::default()
+            });
+            let mut agent = Agent::new(provider.clone(), Registry::empty());
+            for _ in 0..20 {
+                agent.add_message(Role::User, user_text("prior user"));
+                agent.add_message(Role::Assistant, user_text("prior reply"));
+            }
+            agent.add_message(Role::User, user_text("latest task"));
+            let before = agent.session.messages.len();
+            if !overflow {
+                agent
+                    .registry
+                    .compaction()
+                    .write()
+                    .await
+                    .set_budget(1_000_000);
+                agent.update_compaction_usage_from_stream(919_103, None, None);
+            }
+            let result = if streaming {
+                let (tx, _rx) = tokio_mpsc::unbounded_channel();
+                agent.run_turn_streaming_mpsc(tx).await
+            } else {
+                agent.run_turn(false).await.map(|_| ())
+            };
+            assert_eq!(result.is_err(), overflow);
+            let requests = provider.requests.lock().unwrap();
+            assert_eq!(requests.len(), 1);
+            assert_eq!(requests[0].0.len() < before, !overflow);
+            assert!(agent.session.compaction.is_some());
+            assert!(agent.session.messages.len() >= before);
+            agent.add_message(Role::User, user_text("continue"));
+            assert!(agent.native_agent_messages().len() < before);
+        }
+    }
+}
+
 #[tokio::test]
 async fn serverless_relay_manual_compaction_does_not_execute_another_turn() {
     let _sandbox = crate::auth::test_sandbox::AuthTestSandbox::new().unwrap();
```

---

### Incident Patch 2: `88ef5689` (2026-12-13)
**Commit Message**: Compact native serverless agent loops and carry reduced history across gateway turns

**File**: `crates/jcode-app-core/src/agent/compaction.rs` (modified, +6/-0)
```diff
@@ -1,6 +1,12 @@
 use super::*;
 
 impl Agent {
+    pub(crate) async fn gateway_continuation_history(&mut self) -> Vec<Message> {
+        let compaction = self.registry.compaction();
+        let mut manager = compaction.write().await;
+        manager.messages_for_api_with(self.session.provider_messages())
+    }
+
     /// Flush an idle session before optional process replacement. Never abandon
     /// a pending compaction or lose a completed summary that has not been polled.
     pub(crate) fn checkpoint_idle_runtime_upgrade(&mut self) -> Result<()> {
```

**File**: `crates/jcode-app-core/src/serverless_runtime.rs` (modified, +6/-0)
```diff
@@ -419,6 +419,12 @@ impl ByokTenantProvider {
 
 #[async_trait::async_trait]
 impl Provider for ByokTenantProvider {
+    // The gateway owns the native tool loop and sees its full history. The
+    // submitting relay only sees final answers and cannot compact these rounds.
+    fn supports_compaction(&self) -> bool {
+        true
+    }
+
     async fn complete(
         &self,
         messages: &[crate::message::Message],
```

**File**: `crates/jcode-app-core/src/serverless_runtime/conversation.rs` (modified, +50/-1)
```diff
@@ -297,8 +297,10 @@ pub(super) async fn execute(agent: &mut Agent) -> Result<TurnResult> {
         drain.abort();
     }
     result?;
+    // A fresh agent restores this context next turn. Don't resurrect the
+    // entire transcript that just triggered compaction.
+    let messages = agent.gateway_continuation_history().await;
     let session = agent.session_for_history();
-    let messages = session.messages_for_provider_uncached();
     let response = session
         .messages
         .iter()
@@ -349,6 +351,7 @@ mod tests {
     struct ObservingProvider {
         requests: Arc<Mutex<Vec<(Vec<Message>, String)>>>,
         tool_first: bool,
+        reject_first: Option<&'static str>,
     }
 
     #[async_trait::async_trait]
@@ -365,6 +368,11 @@ mod tests {
                 requests.push((messages.to_vec(), system.to_string()));
                 requests.len()
             };
+            if step == 1
+                && let Some(error) = self.reject_first
+            {
+                anyhow::bail!(error);
+            }
             if self.tool_first && step == 1 {
                 return Ok(Box::pin(futures::stream::iter(vec![
                     Ok(StreamEvent::ToolUseStart { id: "gateway-env-1".into(), name: "env".into() }),
@@ -380,6 +388,9 @@ mod tests {
                 }),
             ])))
         }
+        fn supports_compaction(&self) -> bool {
+            self.reject_first.is_some()
+        }
         fn name(&self) -> &str {
             "mock-native-conversation"
         }
@@ -399,6 +410,44 @@ mod tests {
         }
     }
 
+    #[tokio::test]
+    async fn gateway_retries_context_overflow_and_saves_reduced_history() {
+        let _sandbox = crate::auth::test_sandbox::AuthTestSandbox::new().unwrap();
+        for error in [
+            "Stream error: invalid_request_error (context_length_exceeded): Your input exceeds the context window of this model.",
+            "Anthropic API error (400 Bad Request): prompt is too long: 1478156 tokens > 1000000 maximum",
+        ] {
+            let observed = Arc::new(ObservingProvider {
+                reject_first: Some(error),
+                ..Default::default()
+            });
+            let mut session = Session::create(None, None);
+            session.use_external_store();
+            for i in 0..41 {
+                let role = if i % 2 == 0 {
+                    Role::User
+                } else {
+                    Role::Assistant
+                };
+                session.add_message(
+                    role.clone(),
+                    text_message(role, format!("turn {i}")).content,
+                );
+            }
+            let registry = crate::serverless_runtime::serverless_registry(observed.clone()).await;
+            let mut agent = Agent::new_with_session(observed.clone(), registry, session, None);
+            let result = execute(&mut agent).await.unwrap();
+            assert_eq!(result.response, "native answer");
+            let requests = observed.requests.lock().unwrap();
+            assert_eq!(requests.len(), 2);
+            assert!(requests[1].0.len() < requests[0].0.len());
+            let saved = result.context.unwrap().history;
+            assert!(saved.len() < requests[0].0.len());
+            assert!(saved.iter().any(|m| m.to_string().contains("turn 40")));
+            assert!(saved.last().unwrap().to_string().contains("native answer"));
+        }
+    }
+
     #[tokio::test]
     async fn gateway_provider_receives_native_history_and_legacy_second_turn_is_tenant_scoped() {
         let _guard = crate::storage::lock_test_env();
```

**File**: `crates/jcode-app-core/src/serverless_runtime/worker_inference.rs` (modified, +5/-0)
```diff
@@ -61,6 +61,11 @@ impl Provider for WorkerInference {
         )
         .await
     }
+    fn supports_compaction(&self) -> bool {
+        // An agent-style worker manages its own conversation. Raw inference
+        // workers rely on the gateway to keep the native history in budget.
+        !self.owns_loop
+    }
     fn owns_agent_loop(&self) -> bool {
         self.owns_loop
     }
```

**File**: `crates/jcode-app-core/src/serverless_runtime_tests.rs` (modified, +9/-0)
```diff
@@ -757,6 +757,15 @@ async fn byok_exact_route_missing_account_and_legacy_proxy_never_fetch_primary()
     }
 }
 
+#[tokio::test]
+async fn byok_gateway_compacts_both_native_providers() {
+    for (provider, server) in [byok_mock(vec![]).await, openai_mock(vec![]).await] {
+        assert!(provider.supports_compaction());
+        assert!(provider.uses_jcode_compaction());
+        server.await.unwrap();
+    }
+}
+
 #[tokio::test]
 async fn byok_exact_route_forks_own_model_and_account_state() {
     let (provider, server) = byok_mock(vec![]).await;
```

---

### Incident Patch 3: `ff01781d` (2026-12-13)
**Commit Message**: Skip local MCP announcements when the provider owns the agent loop

**File**: `crates/jcode-app-core/src/agent/turn_execution.rs` (modified, +7/-6)
```diff
@@ -851,13 +851,14 @@ impl Agent {
     /// Announce MCP tools that became available after the tool list locked,
     /// by appending a note to the transcript before the next user message.
     ///
-    /// Only used on the fixed `mcp` search/call surface (providers
-    /// without native deferred loading, in any mode but `eager`). The cached
-    /// tool list must never change, so this appended note, which carries
-    /// each tool's input schema, is how the model learns about servers that
-    /// finished connecting mid-session. Each tool is announced once.
+    /// Only used on the fixed `mcp` search/call surface. Agents that own
+    /// their loop receive no local tools, so advertising local names would
+    /// tell them to call tools they cannot access (including on serverless).
     pub(crate) async fn announce_late_mcp_tools(&mut self) {
-        if self.mcp_tools_mode == crate::config::McpToolsMode::Eager || self.native_deferred_mcp() {
+        if self.provider.owns_agent_loop()
+            || self.mcp_tools_mode == crate::config::McpToolsMode::Eager
+            || self.native_deferred_mcp()
+        {
             return;
         }
         let current = self.build_filtered_tool_definitions_raw().await;
```

**File**: `crates/jcode-app-core/src/agent_tests/native_agent_route.rs` (modified, +26/-0)
```diff
@@ -198,6 +198,32 @@ impl Provider for ServerlessRelayProvider {
     }
 }
 
+#[tokio::test]
+async fn serverless_relay_does_not_announce_local_mcp_tools() {
+    let _sandbox = crate::auth::test_sandbox::AuthTestSandbox::new().unwrap();
+    let registry = Registry::empty();
+    register_fake_deferred_mcp_surface(&registry).await;
+    registry
+        .register(
+            "mcp__local__private".into(),
+            Arc::new(FakeMcpTool {
+                name: "private".into(),
+            }),
+        )
+        .await;
+    let mut agent = Agent::new(Arc::new(ServerlessRelayProvider::default()), registry);
+    let initial_messages = agent.session.messages.len();
+    for mode in [
+        crate::config::McpToolsMode::Auto,
+        crate::config::McpToolsMode::OnDemand,
+    ] {
+        agent.mcp_tools_mode = mode;
+        agent.announce_late_mcp_tools().await;
+        assert!(agent.announced_mcp_tools.is_empty());
+        assert_eq!(agent.session.messages.len(), initial_messages);
+    }
+}
+
 #[tokio::test]
 async fn serverless_relay_outer_agent_forwards_native_history_and_saved_system() {
     let _sandbox = crate::auth::test_sandbox::AuthTestSandbox::new().unwrap();
```

#### Recent Merged Pull Requests:
- **PR #2678** (closed): Auto-load matching skills instead of waiting for /skillname (@Jawed-lol)
- **PR #2660** (closed): Detect Ghostty images inside tmux via bundle id and GHOSTTY env (@ashishbinu)
- **PR #2592** (closed): fix: combined session picker fixes (search, env race, cwd grouping) (@alecuba16)
- **PR #2586** (closed): fix: clear master's clippy wave, recovery_attach visibility, resume test contracts and budget ratchets (@alecuba16)
- **PR #2585** (closed): Persist an ACP origin marker on sessions created via the acp adapter (@alecuba16)
- **PR #2583** (closed): fix: update serverless provider tests to the honored exact model route contract (@alecuba16)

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

## X. Checkpoint serverless relay history at context thresholds and on overflow withou

**RULE**:
When implementing operations in `crates/jcode-app-core/src/agent/compaction.rs`, engineers MUST enforce rigorous boundary validation, safe state transitions, and memory/concurrency invariants as established by production defect remediation in 1jehuang/jcode. All inputs crossing module boundaries must be explicitly verified before state persistence.

**WHY**:
Prevents defects observed in production commit `67932a83`: Checkpoint serverless relay history at context thresholds and on overflow without replaying tools. Unvalidated execution paths cause runtime exceptions, race conditions, and silent state corruption under concurrent workloads.

**WHEN TO APPLY**:
Subsystems managing Rust data structures, boundary deserialization, API parsing, or resource lifecycles matching `crates/jcode-app-core/src/agent/compaction.rs`.

**VERIFIED IMPLEMENTATION PATTERN**:
```rust
// Verified production-grade fix pattern:
    // A relay summary request would execute another hosted agent turn. Use
    // the same thresholds, but build a synchronous local checkpoint instead.
    pub(super) fn preflight_relay_context(&mut self) {
        let compaction = self.registry.compaction();
        let due = {
            let Ok(manager) = compaction.try_read() else {
                return;
            };
            let history = self.session.provider_messages();
            manager.should_compact_with(history)
                || manager.hard_context_usage_with(history) >= crate::compaction::CRITICAL_THRESHOLD
        };
        if due {
            self.checkpoint_relay("threshold");
        }
    }

    // The gateway may have executed tools before rejecting the next inference.
    // Prepare the next continuation, never replay the failed turn here.
    pub(super) fn checkpoint_relay_error(&mut self, message: &str) {
        if self.provider.name() == "serverless" && Self::is_context_limit_error(message) {
            self.checkpoint_relay("context rejection");
        }
    }

    fn checkpoint_relay(&mut self, reason: &str) {
        let (notice, _) = self.request_manual_compaction();
        logging::inf
```

**NEGATIVE CONSTRAINT**:
```rust
// Induced defect failure mode:
        if !self.provider.uses_jcode_compaction() || input_tokens == 0 {
```

**VERIFICATION METHOD**:
Automated regression test asserting that input states reproducing defect `67932a83` are properly handled with clean fallback behavior.


## 3. Application to AI-Builder-Brain Project Construction
- **Applied Blueprints**: `astro-tailwind-v4`, `fullstack-ai-saas`, `universal-native-factory`
- **Regression Shield**: Prevents architectural drift across construction cycles.
