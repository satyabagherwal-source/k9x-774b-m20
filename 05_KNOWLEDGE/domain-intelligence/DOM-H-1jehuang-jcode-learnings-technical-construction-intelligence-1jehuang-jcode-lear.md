# Domain H — Technical Construction Intelligence: Technical Construction Intelligence: 1jehuang-jcode-learnings Core Invariants

<!-- PROVENANCE_START
{
  "source_repository": "1jehuang-jcode-learnings",
  "source_url": "unknown",
  "source_version": "HEAD",
  "license": "Open-Source",
  "timestamp": "2027-01-01T21:43:55.737Z",
  "ai_provider": "universal-multi-artifact-distributor",
  "generator_version": "2.0.0-universal",
  "learning_id": "LEARN-EVO-1jehuang-jcode-learnings",
  "canonical_classification": "domain_intelligence"
}
PROVENANCE_END -->
> **Provenance**: Harvested from [1jehuang-jcode-learnings](unknown) (Revision: `HEAD`).  
> **License**: Open-Source | **Timestamp**: `2027-01-01T21:43:55.737Z`  
> **Learning ID**: `LEARN-EVO-1jehuang-jcode-learnings`


## 1. Domain Taxonomy & Context
- **Canonical Domain**: Domain H (Technical Construction Intelligence)
- **Secondary Corroborating Domains**: G (Architecture Intelligence), K (Quality & Verification Intelligence), D (Research & Knowledge Intelligence), I (Content & Information Intelligence), A (Human & Need Intelligence), M (Feedback & Evolution Intelligence), J (Search & Distribution Intelligence), C (Market & Business Intelligence)
- **Confidence Rating**: 85%

## 2. Core Domain Invariants & Discovered Laws
The following architectural invariants have been empirically discovered and recorded from 1jehuang-jcode-learnings:

> **Canonical Learning Artifact**: `07_PROJECT_LEARNING/1jehuang-jcode-learnings.md`  
> **Source**: github ([https://github.com/1jehuang/jcode](https://github.com/1jehuang/jcode))  
> **Source Version**: `b27264fa`  
> **License**: MIT  
> **Synthesized By**: zero-clone-structural-synthesizer  
> **Timestamp**: 2027-01-01T21:43:32.771Z  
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
> **Harvest Timestamp**: 2027-01-01T21:43:32.766Z  
> **Compliance State**: Free Tier Guaranteed | Strict Rate-Limit Backoff Honored  

---

## 1. Context & Architectural Overview
- **Repository / Resource**: `1jehuang/jcode`
- **Description**: High performance coding agent harness written in Rust, built for heavy multi-agent dev workflows
- **Primary Language / Ecosystem**: Rust
- **Discovered Manifests / Configurations**: Cargo.toml, README.md
- **Stars / Engagement**: 24356 stars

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
mod mobile_receipts;
pub(crate) use mobile_receipts::MobileReceipts;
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
mod tool_snapshot;
mod tool_transcript;
use tool_snapshot::ToolSnapshot;
pub use tool_snapshot::enable_daemon_tool_sharing;
mod tools;
mod turn_execution;
mod turn_loops;
mod turn_ownership;
pub(crate) use turn_ownership::{
    RuntimeMutationLease, TurnLease, TurnObserver, TurnPublicationPin,
};
mod turn_streaming_mpsc;
pub use tools::tool_error_result;
pub use turn_streaming_mpsc::{JCODE_NATIVE_TOOLS, take_relayed_round};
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

mod cache_request;
use cache_request::kv_cache_request_event;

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
    #[serde(skip_serializing_if = "Option::is_none")]
    pub prompt_tokens: Option<u64>,
    #[serde(skip_serializing_if = "Option::is_none")]
    pub pricing: Option<crate::protocol::UsagePricingStatus>,
}

#[derive(Debug, Clone)]
struct RewindUndoSnapshot {
    messages: Vec<StoredMessage>,
    provider_session_id: Option<String>,
    session_provider_session_id: Option<String>,
    visible_message_count: usize,
}

/// Runtime-only. Never retain an error, prompt, task output or credential.
struct ElapsedReviewDenial {
    scope: [u8; 32],
    at: tokio::time::Instant,
}

pub struct Agent {
    turn_ownership: turn_ownership::TurnOwnership,
    /// Only this runtime's idle receipt checks can borrow its reopen watcher.
    /// The last viewer leaving must still release the hosted reservation.
    pub(crate) hosted_watch: std::sync::Weak<crate::serverless_client::continuity::RecoverySlot>,
    provider: Arc<dyn Provider>,
    registry: Registry,
    skills: Arc<SkillRegistry>,
    session: Session,
    auto_poke_guard: crate::todo::AutoPokeGuard,
    elapsed_review_denial: Option<ElapsedReviewDenial>,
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
    /// Only published daemon sessions need live receipt observations.
    mobile_receipts: std::sync::OnceLock<MobileReceipts>,
    /// Locked tool list: once the first API request is sent, freeze the tool list
    /// to avoid cache invalidation when MCP tools arrive asynchronously.
    /// Cleared on compaction/reset.
    locked_tools: Option<ToolSnapshot>,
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
        usage: &super::messages::AttemptUsage,
    ) -> Option<ServerEvent> {
        let [_, _, cache_read, _] = usage.counters();
        let reusable = usage.reusable_tokens();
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
            "{label} session={} reason={} harness_caused={} missed={} expected={} read={} wire={:?} documented={:?} detail={:?}",
            self.session.id,
            miss.reason.id(),
            miss.reason.harness_caused(),
            miss.missed_tokens,
            miss.expected_tokens,
            miss.read_tokens,
            miss.wire,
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
use crate::compaction::LocalCompactionReason;

impl Agent {
    pub(crate) async fn gateway_continuation_history(&mut self) -> Vec<Message> {
        let compaction = self.registry.compaction();
        let mut manager = compaction.write().await;
        manager.messages_for_continuation_with(self.session.provider_messages())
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
        let compaction = self.registry.compaction();
        let event = match compaction.try_write() {
            Ok(mut manager) => {
                // Idle checkpoints and global completion notifications visit
                // unrelated agents. Keep their provider caches cold unless
                // applying a task or clamping an offset after a rewind.
                let event = if manager.is_compacting()
                    || manager.compacted_count() > self.session.messages.len()
                {
                    manager.poll_compaction_event_with(self.session.provider_messages())
                } else {
                    manager.take_compaction_event()
                };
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
        let reason = {
            let Ok(manager) = compaction.try_read() else {
                return;
            };
            let history = self.session.provider_messages();
            if manager.hard_context_usage_with(history) >= crate::compaction::CRITICAL_THRESHOLD {
                LocalCompactionReason::Critical
            } else if manager.should_compact_with(history) {
                LocalCompactionReason::Threshold
            } else {
                return;
            }
        };
        let (notice, _) = self.checkpoint_relay(reason);
        logging::info(&format!("Serverless checkpoint (threshold): {notice}"));
    }

    // The gateway may have executed tools before rejecting the next inference.
    // Prepare the next continuation, never replay the failed turn here.
    pub(super) fn checkpoint_relay_error(&mut self, message: &str) {
        if self.provider.name() == "serverless"
            && crate::network_retry::hosted_turn_stop(message).is_none()
            && Self::is_context_limit_error(message)
        {
            let (notice, _) = self.checkpoint_relay(LocalCompactionReason::ContextOverflow);
            logging::info(&format!(
                "Serverless checkpoint (context rejection): {notice}"
            ));
        }
    }

    // A summary request through this relay would start another real agent turn.
    fn checkpoint_relay(&mut self, reason: LocalCompactionReason) -> (String, bool) {
        let compaction = self.registry.compaction();
        let Ok(mut manager) = compaction.try_write() else {
            return ("Compaction is busy. Try again shortly.".into(), false);
        };
        let dropped = match manager.compact_locally_with(self.session.provider_messages(), reason) {
            Ok(count) => count,
            Err(reason) => return (format!("Cannot compact: {reason}"), false),
        };
        self.sync_session_compaction_state_from_manager(&manager);
        drop(manager);
        self.note_compaction_applied();
        self.persist_session_best_effort("serverless checkpoint");
        (
            format!("Compacted {dropped} earlier messages locally. Full transcript retained."),
            true,
        )
    }

    pub fn request_manual_compaction(&mut self) -> (String, bool) {
        if self.provider.name() == "serverless" {
            return self.checkpoint_relay(LocalCompactionReason::Manual);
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
        if self.provider.owns_agent_loop()
            || crate::network_retry::hosted_turn_stop(error).is_some()
        {
            return false;
        }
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
                    let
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
        new_session.capture_route(self.provider.as_ref());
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
        self.invalidate_rewind_observation()?;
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
        self.reset_after_rewind();
        self.persist_session_best_effort("conversation rewind");
        Ok(removed)
    }

    pub fn undo_rewind(&mut self) -> Result<usize, String> {
        let Some(snapshot) = self.rewind_undo_snapshot.take() else {
            return Err("No rewind to undo.".to_string());
        };
        if let Err(error) = self.invalidate_rewind_observation() {
            self.rewind_undo_snapshot = Some(snapshot);
            return Err(error);
        }

        let current_count = self.session.rewind_target_count();
        let restored = snapshot.visible_message_count.saturating_sub(current_count);
        self.session.replace_messages(snapshot.messages);
        self.provider_session_id = snapshot.provider_session_id;
        self.session.provider_session_id = snapshot.session_provider_session_id;
        self.session.updated_at = chrono::Utc::now();
        self.reset_after_rewind();
        self.persist_session_best_effort("conversation rewind undo");
        Ok(restored)
    }

    // A synchronous rewind must not block the runtime or silently retain a
    // prompt from the old transcript. Fail before modifying history or undo.
    fn invalidate_rewind_observation(&self) -> Result<(), String> {
        let compaction = self.registry.compaction();
        let mut manager = compaction
            .try_write()
            .map_err(|_| "Compaction is busy. Retry the rewind when it finishes.".to_string())?;
        manager.clear_observed_input_tokens();
        Ok(())
    }

    fn reset_after_rewind(&mut self) {
        self.reset_mobile_receipts();
        crate::session_telemetry::clear_context(&self.session.id);
        crate::session_metrics::invalidate_context(&self.session.id);
        self.last_usage = TokenUsage {
            pricing: Some(crate::protocol::UsagePricingStatus::Partial),
            ..Default::default()
        };
        self.cache_tracker.reset();
        self.kv_cache_monitor.reset();
        self.locked_tools = None;
        self.reset_tool_output_tracking();
    }
}

```


### D2: Asynchronous State & Concurrency
- Analyzed concurrency guarantees, async pipelines, and event handling from PR resolutions and commit changes.

### D3: Error Boundaries, Recovery & Rollbacks
- Exception handling patterns and defect resolutions extracted from closed production bug issues:
- **Issue #2711** (2026-12-16): **sdk/typescript: event listeners and accept timer leak when sendMessage fails**
  *Symptoms*: `JcodeClient.run()` opens `this.events(sessionId)` and then awaits `sendMessage()`. If the write throws (for example EPIPE on a broken transport, or a closed client), `stream.return()` is never called.  The stream's `"event"` and `"close"` listeners stay attached to the client, and every later event is buffered into a queue nobody reads.  `sendMessage()` and `sendMessageWithReminder()` have the same shape. They call `waitForEvent()` for `message_accepted`, which attaches `"event"` and `"close"` listeners and a 10s timer. Then they call `notify()`.  If `notify()` throws, nothing cancels the waiter, so both listeners and the timer remain until the timeout fires.  Repro: connect a client, make `transport.write` throw, then call `client.run(...)` or `client.sendMessage(...)` in a loop. `client.listenerCount("event")` grows by one or two per failed call.  Expected: a failed send leaves the listener counts unchanged and clears the timer.  Affected: `sdk/typescript/src/client.ts`. `globalEvents()` is not affected because its child-connection catch already closes the child. 

- **Issue #2699** (2026-12-16): **swarm await_members never matches stopped workers (status 'unknown') and fires late timeout notices**
  *Symptoms*: ## Problem  `swarm await_members` does not end when its workers finish and are stopped. It runs until its timeout. Then jcode posts a late notice to the session:  > A swarm await you started just resolved. Review the result and continue if useful.  The notice shows `timed out · 0/2 matched · 2 unknown`.  ## Steps  1. Run `/implement-spec <issue>`. The agent spawns swarm workers and calls `await_members` with a timeout. 2. The workers finish. The coordinator stops them. 3. Wait for the timeout.  ## Expected  The await ends when its workers reach a terminal state. A worker that was stopped and removed counts as `stopped`. No late notice comes after the work is done.  ## Actual  - When a worker is stopped, jcode removes it from the swarm list. - The await then cannot find the worker and marks it `unknown`. - `unknown` is not in the default `target_status` set (ready, completed, stopped, failed), so the await never matches. - Each await runs to its full timeout. One spec run started several awaits, so the session got several late "resolved" notices, hours after the work ended. - The notice says "you started", but the agent started the await, not the user.  ## Suggested fix  - Treat a removed or unknown member as terminal (`stopped`), or - Cancel pending awaits when all their members are stopped or removed. - Do not post a "resolved" notice for an await whose members all ended earlier.  Related: #589 (terminated workers reported as `unknown`).  jcode v1.4.1-dev (5d312f438), Linux.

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

### Incident Patch 1: `716cc789` (2027-01-01)
**Commit Message**: Fail closed on invalid update evidence and distinguish Cloud status from quiet worker output

**File**: `crates/jcode-app-core/src/server/reload.rs` (modified, +4/-1)
```diff
@@ -210,7 +210,10 @@ pub(super) async fn await_reload_signal(
                 }
             }
             #[cfg(not(unix))]
-            let _ = staged;
+            crate::logging::info(&format!(
+                "Verified {} will be used on next start",
+                staged.version
+            ));
             continue;
         }
         let hosted_idle = if hosted_daemon() {
```

**File**: `crates/jcode-app-core/src/server/reload_exec_target.rs` (modified, +0/-17)
```diff
@@ -2,23 +2,6 @@
 
 use super::*;
 
-/// Keep the publication lock until exec. This path deliberately ignores all
-/// mtime-based discovery, self-dev channels and managed service launchers.
-#[cfg(unix)]
-pub(in crate::server) fn verified_cloud_target(
-    staged: &crate::update::Staged,
-) -> anyhow::Result<(PathBuf, std::fs::File)> {
-    let lock = crate::update::install_lock(&build::builds_dir()?)?;
-    anyhow::ensure!(
-        crate::config::Config::load_strict()?
-            .display
-            .auto_server_reload
-            && staged.verified(),
-        "verified client files, channel or reload preferences changed"
-    );
-    Ok((staged.path.clone(), lock))
-}
-
 pub(crate) fn server_update_candidate(is_selfdev_session: bool) -> Option<(PathBuf, &'static str)> {
     build::shared_server_update_candidate(is_selfdev_session)
 }
```

**File**: `crates/jcode-app-core/src/server/runtime_upgrade.rs` (modified, +25/-3)
```diff
@@ -396,6 +396,23 @@ pub(super) async fn handle(
     }
 }
 
+/// Keep the publication lock until exec. This path deliberately ignores all
+/// mtime-based discovery, self-dev channels and managed service launchers.
+#[cfg(unix)]
+fn verified_cloud_target(
+    staged: &crate::update::Staged,
+) -> anyhow::Result<(PathBuf, std::fs::File)> {
+    let lock = crate::update::install_lock(&jcode_build_support::builds_dir_path()?)?;
+    anyhow::ensure!(
+        crate::config::Config::load_strict()?
+            .display
+            .auto_server_reload
+            && staged.verified(),
+        "verified client files, channel or reload preferences changed"
+    );
+    Ok((staged.path.clone(), lock))
+}
+
 /// The verified installer, never a socket request, selects this artifact.
 /// Ok means temporarily busy. The owned reservation is released on every
 /// return. Successful exec does not return. Never unlink the serving socket
@@ -421,7 +438,7 @@ pub(super) async fn activate_cloud(
     };
     let staged = staged.clone();
     let (_install_lock, prepared) = tokio::task::spawn_blocking(move || -> Result<_> {
-        let (path, lock) = super::util::verified_cloud_target(&staged)?;
+        let (path, lock) = verified_cloud_target(&staged)?;
         let metadata = identity(&path)?;
         Ok((
             lock,
@@ -441,11 +458,16 @@ pub(super) async fn activate_cloud(
         .stdout(Stdio::null())
         .stderr(Stdio::null());
     super::write_reload_state(request_id, "cloud", super::ReloadPhase::Starting, None);
-    let _ = tokio::time::timeout(
+    if tokio::time::timeout(
         Duration::from_millis(500),
         super::client_session::notify_reloading(members),
     )
-    .await;
+    .await
+    .is_err()
+    {
+        super::write_reload_state(request_id, "cloud", super::ReloadPhase::Failed, None);
+        bail!("client reload notification timed out");
+    }
     let result = replace_after_delivery_checkpoint(&mut command, delivery, &prepared);
     super::write_reload_state(request_id, "cloud", super::ReloadPhase::Failed, None);
     match result {
```

**File**: `crates/jcode-app-core/src/server/util.rs` (modified, +0/-2)
```diff
@@ -69,8 +69,6 @@ pub(crate) async fn get_shared_mcp_pool(
 
 #[path = "reload_exec_target.rs"]
 mod reload_exec_target;
-#[cfg(unix)]
-pub(super) use reload_exec_target::verified_cloud_target;
 pub(crate) use reload_exec_target::{reload_exec_target, server_update_candidate};
 
 /// Capability marker. `jcode cloud runtime reload` greps the running daemon's
```

**File**: `crates/jcode-app-core/src/serverless_client/turn_events.rs` (modified, +7/-1)
```diff
@@ -191,7 +191,13 @@ pub(super) async fn read_turn_events(
                 // A sparse delta may already describe the next request.
                 let mut frame = jcode_serverless::gateway::LiveTurnProgress {
                     // A newer display schema must not lose work in this frame.
-                    runtime: runtime.and_then(|r| serde_json::from_value(r).ok()),
+                    runtime: runtime.and_then(|r| match serde_json::from_value(r) {
+                        Ok(notice) => Some(notice),
+                        Err(_) => {
+                            crate::logging::warn("Ignoring an unreadable Cloud runtime notice");
+                            None
+                        }
+                    }),
                     served_account,
                     served_model,
                     execution_machine,
```

**File**: `crates/jcode-app-core/src/serverless_client/upgrade.rs` (modified, +10/-10)
```diff
@@ -13,14 +13,12 @@ fn incompatible(health: &Value) -> Result<Option<Runtime>> {
     if !advertised {
         return Ok(None); // legacy gateway
     }
-    let runtime: Runtime = serde_json::from_value(health["runtime"].clone())
-        .ok()
-        .filter(Runtime::valid)
-        .ok_or_else(|| {
-            anyhow::anyhow!(
-                "Cannot verify the Cloud runtime protocol. No inference request was sent."
-            )
-        })?;
+    let invalid = || {
+        anyhow::anyhow!("Cannot verify the Cloud runtime protocol. No inference request was sent.")
+    };
+    let runtime: Runtime =
+        serde_json::from_value(health["runtime"].clone()).map_err(|_| invalid())?;
+    ensure!(runtime.valid(), invalid());
     Ok((!runtime.accepts(PROTOCOL)).then_some(runtime))
 }
 
@@ -46,7 +44,9 @@ pub(super) fn refusal(body: &str) -> Option<Runtime> {
         error: String,
         runtime: Runtime,
     }
-    let reply: Refusal = serde_json::from_str(body).ok()?;
+    let Ok(reply) = serde_json::from_str::<Refusal>(body) else {
+        return None;
+    };
     (reply.error == "client_upgrade_required"
         && reply.runtime.valid()
         && !reply.runtime.accepts(PROTOCOL))
@@ -110,7 +110,7 @@ fn still_front(health: &Value, target: &Runtime) -> bool {
     let mut expected = target.clone();
     let routes = std::mem::take(&mut expected.handoffs);
     health["ok"] == true
-        && incompatible(health).ok().flatten().as_ref() == Some(&expected)
+        && matches!(incompatible(health), Ok(Some(front)) if front == expected)
         && health["capabilities"]
             .as_array()
             .is_some_and(|caps| routes.iter().all(|route| caps.iter().any(|c| c == route)))
```

**File**: `crates/jcode-app-core/src/serverless_client/worker_live_tests.rs` (modified, +19/-0)
```diff
@@ -93,6 +93,21 @@ async fn live_worker(
     Ok((gateway, Arc::new(provider), scoped))
 }
 
+// The connection identity is a single display event, not model output.
+// Check it explicitly rather than ignoring arbitrary status or worker frames.
+async fn expect_runtime(stream: &mut EventStream) -> Result<()> {
+    let event = tokio::time::timeout(Duration::from_secs(15), stream.next())
+        .await?
+        .context("missing runtime identity")??;
+    assert!(
+        matches!(event, StreamEvent::StatusDetail { ref detail }
+        if detail.starts_with(&format!("Cloud v{} (", jcode_build_meta::semver()))
+            && detail.ends_with(" · protocol v2")),
+        "unexpected first event: {event:?}"
+    );
+    Ok(())
+}
+
 #[tokio::test]
 async fn execution_machine_follows_selected_worker_during_a_quiet_turn() -> Result<()> {
     use crate::tool::remote_exec;
@@ -124,6 +139,7 @@ async fn execution_machine_follows_selected_worker_during_a_quiet_turn() -> Resu
     let mut stream = provider
         .complete(&[Message::user("start")], &[], "", None)
         .await?;
+    expect_runtime(&mut stream).await?;
     tokio::time::timeout(Duration::from_secs(15), async {
         for expected in [Some("desk"), Some("jcode-cloud"), None] {
             while provider.execution_machine().as_deref() != expected {
@@ -187,6 +203,7 @@ async fn a_reconnected_native_device_updates_only_previously_visited_rows() -> R
     let mut stream = provider
         .complete(&[Message::user("start")], &[], "", None)
         .await?;
+    expect_runtime(&mut stream).await?;
     let rows = || provider.execution_environments(session);
     tokio::time::timeout(Duration::from_secs(15), async {
         let mut first = Some(desk);
@@ -277,6 +294,7 @@ async fn video_preview_crosses_the_live_stream_before_any_model_output() -> Resu
     let mut stream = provider
         .complete(&[Message::user("colors?")], &[], "", None)
         .await?;
+    expect_runtime(&mut stream).await?;
     tokio::time::timeout(Duration::from_secs(15), async {
         let first = stream.next().await.context("missing preview notice")??;
         assert!(matches!(first, StreamEvent::StatusDetail { detail } if detail == PREVIEW));
@@ -330,6 +348,7 @@ async fn gateway_lane_status_reaches_relay_during_a_quiet_coordinator_turn() ->
     let mut stream = provider
         .complete(&[Message::user("start")], &[], "", None)
         .await?;
+    expect_runtime(&mut stream).await?;
     tokio::time::timeout(Duration::from_secs(15), async {
         loop {
             let workers = crate::serverless_todos::workers(session);
```

**File**: `crates/jcode-app-core/src/tool/selfdev/tests.rs` (modified, +5/-9)
```diff
@@ -441,22 +441,18 @@ async fn do_reload_returns_after_ack_in_direct_mode() {
     });
 
     tokio::time::sleep(std::time::Duration::from_millis(20)).await;
-    server::acknowledge_reload_signal(&crate::server::ReloadSignal {
+    let mut signal = crate::server::ReloadSignal {
         staged: None,
         hash: "direct-hash".to_string(),
         triggering_session: None,
         prefer_selfdev_binary: true,
         request_id: "ignored".to_string(),
-    });
+    };
+    server::acknowledge_reload_signal(&signal);
 
     tokio::time::sleep(std::time::Duration::from_millis(20)).await;
-    server::acknowledge_reload_signal(&crate::server::ReloadSignal {
-        staged: None,
-        hash: "direct-hash".to_string(),
-        triggering_session: None,
-        prefer_selfdev_binary: true,
-        request_id,
-    });
+    signal.request_id = request_id;
+    server::acknowledge_reload_signal(&signal);
 
     let ack = waiter
         .await
```

---

### Incident Patch 2: `a90f59a7` (2027-01-01)
**Commit Message**: Prepare v1.12.2 with protocol-aware Cloud continuity

**File**: `Cargo.lock` (modified, +1/-1)
```diff
@@ -3689,7 +3689,7 @@ checksum = "92ecc6618181def0457392ccd0ee51198e065e016d1d527a7ac1b6dc7c1f09d2"
 
 [[package]]
 name = "jcode"
-version = "1.12.1"
+version = "1.12.2"
 dependencies = [
  "anyhow",
  "async-stream",
```

**File**: `Cargo.toml` (modified, +1/-1)
```diff
@@ -1,6 +1,6 @@
 [package]
 name = "jcode"
-version = "1.12.1"
+version = "1.12.2"
 description = "Possibly the greatest coding agent ever built — blazing-fast TUI, multi-model, swarm coordination, 30+ tools"
 edition = "2024"
 autobins = false
```

**File**: `changelog/index.json` (modified, +4/-0)
```diff
@@ -1,5 +1,9 @@
 {
   "entries": [
+    {
+      "version": "1.12.2",
+      "date": "2027-01-01"
+    },
     {
       "version": "1.12.1",
       "date": "2027-01-01"
```

**File**: `changelog/v1.12.2.json` (added, +18/-0)
```diff
@@ -0,0 +1,18 @@
+{
+  "version": "1.12.2",
+  "date": "2027-01-01",
+  "title": "Keep Cloud work moving through planned updates",
+  "highlights": [
+    "Compatible Cloud turns can move to a new runtime after a tool finishes, without repeating the command or resending your message",
+    "Cloud shows the current and target runtime, the connection protocol needed, and what is keeping a turn on its original server",
+    "Cloud starts a verified client update only when a newer connection protocol is required. A routine runtime change no longer triggers the startup installer"
+  ],
+  "improvements": [
+    "If a hosted turn still needs a connected laptop, the original server keeps that connection available until the work can move safely",
+    "A verified Unix relay can reload after active commands, queued results and session checkpoints have settled"
+  ],
+  "fixes": [
+    "Custom, modified, pinned and opted-out installations stay in place and receive instructions instead of an automatic Cloud upgrade",
+    "An unconfirmed tool outcome keeps the turn on its original server instead of repeating work"
+  ]
+}
```

---

### Incident Patch 3: `0c92f98d` (2027-01-01)
**Commit Message**: Require verified overlapping runtimes and acknowledge exact handoff targets on roll and rollback

**File**: `scripts/serverless/jcode-serverless-roll` (modified, +67/-17)
```diff
@@ -20,6 +20,7 @@ PENDING = Path('/etc/jcode-serverless/roll-next')
 HOOK = '/usr/bin/touch -c /run/jcode-serverless-roll/request'
 FRONT = 8788
 GUARDED_HANDOFF = {'handoff.v1', 'handoff.guarded.v1', 'handoff.delivery.v1'}
+RUNTIME_UPGRADE = 'runtime.upgrade.v1'
 MOBILE_CLOUD = 'mobile.cloud.v1'
 MOBILE_OWNER = 'mobile.owner.v1'
 NATIVE_INBOX = 'native.inbox.v1'
@@ -211,21 +212,41 @@ def restore(switch, target, original):
     require(route()[1] == original, 'rollback failed, inspect route immediately')
 
 
-def request(port, path, token=None, method='GET'):
+def request(port, path, token=None, method='GET', body=None):
     # Caddy's uid, not root, is routed to the current generation.
     if port == FRONT:
         port, _ = route()
     # Fresh TCP connection even across cutover. Never follow redirects or use proxies.
     conn = http.client.HTTPConnection('127.0.0.1', port, timeout=10)
     try:
         headers = {'X-Jcode-Admin-Token': token} if token else {}
-        conn.request(method, path, headers=headers)
+        if body is not None:
+            headers['Content-Type'] = 'application/json'
+        conn.request(method, path, body=body, headers=headers)
         response = conn.getresponse()
         return response.status, response.read()
     finally:
         conn.close()
 
 
+def valid_runtime(runtime):
+    numbers = ('protocol', 'min_protocol', 'checkpoint')
+    return (isinstance(runtime, dict) and runtime.keys() == {'revision', 'semver', *numbers}
+            and isinstance(runtime['revision'], str) and re.fullmatch('[0-9a-f]{7,40}', runtime['revision'])
+            and isinstance(runtime['semver'], str) and re.fullmatch('[a-zA-Z0-9.+-]{1,48}', runtime['semver'])
+            and all(type(runtime[k]) is int and 1 <= runtime[k] <= 65535 for k in numbers)
+            and runtime['min_protocol'] <= runtime['protocol'])
+
+
+def check_upgrade(source, target):
+    # Legacy peers speak v1 only. Require a bridge release for incompatible changes.
+    legacy = dict(min_protocol=1, protocol=1, checkpoint=1)
+    source, target = source or legacy, target or legacy
+    require(source['min_protocol'] <= target['protocol'] and target['min_protocol'] <= source['protocol'],
+            'incompatible gateway protocols')
+    require(source['checkpoint'] == target['checkpoint'], 'incompatible gateway checkpoints')
+
+
 def probe(port, token, revision, required=()):
     code, body = request(port, '/health')
     require(code == 200, 'health check failed')
@@ -241,21 +262,38 @@ def probe(port, token, revision, required=()):
     code, body = request(port, path, token)
     require(code == 200, 'admin authentication failed')
     status = json.loads(body)
-    require(status['ok'] is True and status['version'] == revision, 'incorrect gateway revision')
+    require(status['ok'] is True and status.get('version') == revision, 'incorrect gateway revision')
     require(not status.get('draining', False), 'gateway is draining')
+    runtime = None
+    if RUNTIME_UPGRADE in caps:
+        runtime = health.get('runtime')
+        require(valid_runtime(runtime) and runtime['revision'] == revision
+                and runtime['semver'] == status.get('runtime_semver'), 'invalid gateway runtime')
     if required:
         require(type(status.get('resumed_on_boot')) is int and status['resumed_on_boot'] == 0,
                 'candidate recovered live turns')
-    return caps, status
+    return caps, status, runtime
+
+
+def reprobe(port, token, revision, approved, required=()):
+    caps, _, runtime = probe(port, token, revision, required)
+    require(runtime == approved, 'gateway runtime changed')
+    return caps
 
 
-def drain(port, token, desired):
+def drain(port, token, desired, target=None):
     action = 'drain' if desired else 'undrain'
-    code, body = request(port, '/v1/admin/' + action, token, 'POST')
-    if code == 404 and desired:
+    payload = json.dumps(target).encode() if target is not None else None
+    code, body = request(port, '/v1/admin/' + action, token, 'POST', payload)
+    if code == 404 and desired and target is None:
         print('Legacy gateway: waiting for natural disconnects')
         return False
-    require(code == 200 and json.loads(body)['draining'] is desired, action + ' refused')
+    result = json.loads(body) if code == 200 else None
+    require(isinstance(result, dict) and result.get('draining') is desired, action + ' refused')
+    if target is not None:
+        # Python equality alone would accept true or 1.0 in place of the integer 1.
+        require(valid_runtime(result.get('target')) and result['target'] == target,
+                'drain target mismatch')
     return desired
 
 
@@ -419,7 +457,7 @@ def roll(previous, revision):
     listener(port, before)
     token = environ(before).get(b'JCODE_ADMIN_TOKEN')
     require(token, 'missing admin token')
-    retained, _ = probe(port, token, previous)
+    retained, _, old_runtime = probe(port, token, p
```

**File**: `scripts/serverless/test_roll.py` (modified, +129/-8)
```diff
@@ -41,6 +41,7 @@ def setUp(self):
         self.on_enable = None
         self.caps = ['exact_route.v1', 'handoff.v1', 'handoff.guarded.v1', 'handoff.delivery.v1']
         self.old_caps = self.caps.copy()
+        self.runtimes, self.semvers, self.posts = {}, {}, []
         self.broken = 0
         self.unready = self.partial = False
         self.resumed = 0
@@ -146,7 +147,17 @@ def command(self, exe, *args):
                 self.active = 8803
         return ''
 
-    def request(self, port, path, token=None, method='GET'):
+    def upgrade(self, *, legacy=False):
+        for port, caps, revision, semver in [(8803, self.old_caps, self.previous, '1.2.3'),
+                                             (8804, self.caps, '123456789', '9.0.0')]:
+            if port == 8803 and legacy:
+                continue
+            caps.append('runtime.upgrade.v1')
+            self.semvers[port] = semver
+            self.runtimes[port] = dict(revision=revision, semver=semver, protocol=2,
+                                       min_protocol=1, checkpoint=1)
+
+    def request(self, port, path, token=None, method='GET', body=None):
         front = port == 8788
         if front:
             port = self.active
@@ -156,30 +167,39 @@ def request(self, port, path, token=None, method='GET'):
                     return 503, b'{}'
         if path == '/health':
             caps = self.caps if port == 8804 else self.old_caps
-            return 200, json.dumps(dict(ok=True, capabilities=caps))
+            health = dict(ok=True, capabilities=caps)
+            if port in self.runtimes:
+                health['runtime'] = self.runtimes[port]
+            return 200, json.dumps(health)
         if token is None:
             return (200 if port == 8804 and self.allow_anon else 401), b''
         self.assertEqual(token, b'private')
         if path == '/v1/admin/status':
-            if front and port == 8803:
-                self.events.append('restored status')
+            if front:
+                self.events.append('restored status' if port == 8803 else 'candidate status')
             return 200, json.dumps(dict(ok=True, version=self.previous if port == 8803 else '123456789',
+                                        runtime_semver=self.semvers.get(port),
                                         resumed_on_boot=self.resumed, **self.activity,
                                         draining=self.draining if port == 8803 else self.candidate_draining))
+        reply = {}
+        if body is not None:
+            reply['target'] = json.loads(body)
+            self.assertIsInstance(reply['target'], dict)
+        self.posts.append((port, path, reply.get('target')))
         if port == 8804:
             self.events.append(('candidate', path))
             self.assertEqual((method, path), ('POST', '/v1/admin/drain'))
             self.assertEqual(self.active, 8803)
             self.assertFalse(self.draining)
             self.candidate_draining = True
-            return 200, json.dumps(dict(draining=True))
+            return 200, json.dumps(dict(draining=True, **reply))
         self.assertEqual((port, method), (8803, 'POST'))
         self.assertIn(path, ('/v1/admin/drain', '/v1/admin/undrain'))
         self.events.append(path)
         if 'handoff.v1' not in self.old_caps:
             return 404, b''
         self.draining = path.endswith('/drain')
-        return 200, json.dumps(dict(draining=self.draining))
+        return 200, json.dumps(dict(draining=self.draining, **reply))
 
     def roll(self):
         self.r.roll(self.previous, '123456789')
@@ -589,6 +609,101 @@ def lose_owner(port, path, *args):
         self.assertNotIn(('stop', self.new), self.events)
         self.assertNotIn(('stop', self.old), self.events)
 
+    def test_runtime_drain_targets_verified_front_at_protocol_boundary(self):
+        self.upgrade()
+        self.runtimes[8804].update(min_protocol=2, protocol=3)
+        self.roll()
+        self.assertEqual(self.posts, [(8803, '/v1/admin/drain', self.runtimes[8804])])
+        self.assertLess(self.events.index('candidate status'), self.events.index('/v1/admin/drain'))
+
+    def test_runtime_first_upgrade_requires_v1_and_keeps_both_drains_empty(self):
+        self.upgrade(legacy=True)
+        self.runtimes[8804]['min_protocol'] = 2
+        self.refused_before_switch('incompatible gateway protocols')
+        self.assertNotIn(('enable', self.new), self.events)
+        self.runtimes[8804]['min_protocol'] = 1
+        self.broken = 2
+        with self.assertRaisesRegex(self.r.Refused, 'health check failed'):
+            self.roll()
+        self.assertEqual(self.posts, [(8803, '/v1/admin/drain', None),
+                                      (8803, '/v1/admin/undrain', None),
+                                      (8804, '/v1/admin/drain', None)])
+
+    def test_runtime_needs_bridge_before_switch(self):
+        self.upgrade()
+        self.runtimes[8804].update(min_protocol=3, 
```

#### Recent Merged Pull Requests:
- **PR #3288** (closed): feat(emacs-ui): optional posframe display for info windows (@orlfly)
- **PR #3266** (closed): Route interactive tool approvals to Harness API clients (@orlfly)
- **PR #3220** (closed): fix: the runtime dir never follows TMPDIR (@timorunge)
- **PR #3213** (closed): Drop non-existent DeepSeek medium effort tier (@developergokselglobal)
- **PR #2831** (closed): fix(command-risk): treat globs under protected paths as catastrophic (@mpfaffenberger)
- **PR #2786** (closed): Retry a concurrent hosted leaf create and sort enumerated session ids (@alecuba16)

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

## X. Fail closed on invalid update evidence and distinguish Cloud status from quiet w

**RULE**:
When implementing operations in `crates/jcode-app-core/src/server/reload.rs`, engineers MUST enforce rigorous boundary validation, safe state transitions, and memory/concurrency invariants as established by production defect remediation in 1jehuang/jcode. All inputs crossing module boundaries must be explicitly verified before state persistence.

**WHY**:
Prevents defects observed in production commit `716cc789`: Fail closed on invalid update evidence and distinguish Cloud status from quiet worker output. Unvalidated execution paths cause runtime exceptions, race conditions, and silent state corruption under concurrent workloads.

**WHEN TO APPLY**:
Subsystems managing Rust data structures, boundary deserialization, API parsing, or resource lifecycles matching `crates/jcode-app-core/src/server/reload.rs`.

**VERIFIED IMPLEMENTATION PATTERN**:
```rust
// Verified production-grade fix pattern:
            crate::logging::info(&format!(
                "Verified {} will be used on next start",
                staged.version
            ));
```

**NEGATIVE CONSTRAINT**:
```rust
// Induced defect failure mode:
            let _ = staged;
```

**VERIFICATION METHOD**:
Automated regression test asserting that input states reproducing defect `716cc789` are properly handled with clean fallback behavior.


## 3. Application to AI-Builder-Brain Project Construction
- **Applied Blueprints**: `astro-tailwind-v4`, `fullstack-ai-saas`, `universal-native-factory`
- **Regression Shield**: Prevents architectural drift across construction cycles.
