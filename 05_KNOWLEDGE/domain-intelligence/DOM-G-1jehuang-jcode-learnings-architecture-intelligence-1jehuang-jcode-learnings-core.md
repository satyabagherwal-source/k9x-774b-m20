# Domain G — Architecture Intelligence: Architecture Intelligence: 1jehuang-jcode-learnings Core Invariants

<!-- PROVENANCE_START
{
  "source_repository": "1jehuang-jcode-learnings",
  "source_url": "unknown",
  "source_version": "HEAD",
  "license": "Open-Source",
  "timestamp": "2026-12-24T00:40:58.131Z",
  "ai_provider": "universal-multi-artifact-distributor",
  "generator_version": "2.0.0-universal",
  "learning_id": "LEARN-EVO-1jehuang-jcode-learnings",
  "canonical_classification": "domain_intelligence"
}
PROVENANCE_END -->
> **Provenance**: Harvested from [1jehuang-jcode-learnings](unknown) (Revision: `HEAD`).  
> **License**: Open-Source | **Timestamp**: `2026-12-24T00:40:58.131Z`  
> **Learning ID**: `LEARN-EVO-1jehuang-jcode-learnings`


## 1. Domain Taxonomy & Context
- **Canonical Domain**: Domain G (Architecture Intelligence)
- **Secondary Corroborating Domains**: H (Technical Construction Intelligence), K (Quality & Verification Intelligence), I (Content & Information Intelligence), M (Feedback & Evolution Intelligence), F (Design Intelligence), A (Human & Need Intelligence), D (Research & Knowledge Intelligence), J (Search & Distribution Intelligence), L (Deployment & Operations Intelligence), C (Market & Business Intelligence)
- **Confidence Rating**: 64%

## 2. Core Domain Invariants & Discovered Laws
The following architectural invariants have been empirically discovered and recorded from 1jehuang-jcode-learnings:

> **Canonical Learning Artifact**: `07_PROJECT_LEARNING/1jehuang-jcode-learnings.md`  
> **Source**: github ([https://github.com/1jehuang/jcode](https://github.com/1jehuang/jcode))  
> **Source Version**: `cb62a153`  
> **License**: MIT  
> **Synthesized By**: zero-clone-structural-synthesizer  
> **Timestamp**: 2026-12-24T00:40:45.131Z  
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
> **Harvest Timestamp**: 2026-12-24T00:40:45.123Z  
> **Compliance State**: Free Tier Guaranteed | Strict Rate-Limit Backoff Honored  

---

## 1. Context & Architectural Overview
- **Repository / Resource**: `1jehuang/jcode`
- **Description**: High performance coding agent harness written in Rust, built for heavy multi-agent dev workflows
- **Primary Language / Ecosystem**: Rust
- **Discovered Manifests / Configurations**: Cargo.toml, README.md
- **Stars / Engagement**: 23959 stars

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
    /// output tail to 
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
                    let dropped = match manager.hard_compact_with(all_messages) {
                        Ok(dropped) => dropped,
                        Err(reason) => {
                            logging::warn(&format!(
                                "Context-limit auto-recovery failed: hard compact failed ({})",
                                reason
                            ));
                            return false;
 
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

### Incident Patch 1: `5f67e8f6` (2026-12-24)
**Commit Message**: Serialize HOME overrides in the Bash pre-dispatch regression tests

The two canary tests ran concurrently under the combined AgentGrep and Bash suite, occasionally overriding each other’s temporary home. Test both dispatch modes under the existing environment lock with an RAII restore.

**File**: `crates/jcode-app-core/src/tool/bash_tests.rs` (modified, +21/-46)
```diff
@@ -1007,29 +1007,25 @@ fn gate_ctx(working_dir: &str) -> ToolContext {
     }
 }
 
-#[tokio::test]
-async fn bash_refuses_to_delete_the_home_directory() {
-    // The #604 incident, at the real tool boundary.
+fn assert_home_deletion_refused(background: bool) {
+    // The foreground and background cases run in parallel, but HOME is a
+    // process-wide overlay. Keep it stable until the dispatch decision.
+    let _lock = crate::storage::lock_test_env();
     let temp = tempfile::tempdir().expect("temp home");
     let home = temp.path().to_string_lossy().to_string();
-    let previous = jcode_env::var("HOME").ok();
-    // SAFETY: single-threaded test setup; restored below.
-    jcode_env::set_var("HOME", &home);
+    let _home = jcode_env::EnvVarGuard::set("HOME", &home);
 
     let canary = temp.path().join("precious.txt");
     std::fs::write(&canary, "user data").expect("write canary");
 
-    let result = BashTool::new()
-        .execute(
-            serde_json::json!({ "command": format!("rm -rf {home}") }),
+    let result = tokio::runtime::Builder::new_current_thread()
+        .enable_all()
+        .build()
+        .unwrap()
+        .block_on(BashTool::new().execute(
+            json!({"command": format!("rm -rf {home}"), "run_in_background": background}),
             gate_ctx("/tmp"),
-        )
-        .await;
-
-    match previous {
-        Some(value) => jcode_env::set_var("HOME", value),
-        None => jcode_env::remove_var("HOME"),
-    }
+        ));
 
     let error = result.expect_err("deleting HOME must be refused");
     assert!(
@@ -1042,6 +1038,12 @@ async fn bash_refuses_to_delete_the_home_directory() {
     );
 }
 
+#[test]
+fn bash_refuses_to_delete_the_home_directory() {
+    // The #604 incident, at the real tool boundary.
+    assert_home_deletion_refused(false);
+}
+
 #[tokio::test]
 async fn bash_holds_a_risky_delete_until_justified_then_runs_it() {
     let temp = tempfile::tempdir().expect("temp dir");
@@ -1111,40 +1113,13 @@ async fn bash_does_not_interfere_with_ordinary_commands() {
     }
 }
 
-#[tokio::test]
-async fn indirect_dispatch_paths_cannot_bypass_the_gate() {
+#[test]
+fn indirect_dispatch_paths_cannot_bypass_the_gate() {
     // batch, and every other caller, dispatch through Tool::execute rather than
     // reimplementing it, so the gate lives at the only chokepoint. Assert that
     // directly: calling execute for a background job (the one path that returns
     // early) is still gated.
-    let temp = tempfile::tempdir().expect("temp home");
-    let home = temp.path().to_string_lossy().to_string();
-    let previous = jcode_env::var("HOME").ok();
-    // SAFETY: single-threaded test setup; restored below.
-    jcode_env::set_var("HOME", &home);
-    let canary = temp.path().join("precious.txt");
-    std::fs::write(&canary, "user data").expect("canary");
-
-    let result = BashTool::new()
-        .execute(
-            serde_json::json!({
-                "command": format!("rm -rf {home}"),
-                "run_in_background": true,
-            }),
-            gate_ctx("/tmp"),
-        )
-        .await;
-
-    match previous {
-        Some(value) => jcode_env::set_var("HOME", value),
-        None => jcode_env::remove_var("HOME"),
-    }
-
-    assert!(
-        result.is_err(),
-        "background dispatch must be gated too, not just foreground"
-    );
-    assert!(canary.exists(), "the file must survive a backgrounded call");
+    assert_home_deletion_refused(true);
 }
 
 #[test]
```

---

### Incident Patch 2: `fe41eb31` (2026-12-24)
**Commit Message**: Keep slow foreground Bash receipts on the issuing gateway connection

Move the same receive future to a session-owned task at the requested soft timeout instead of losing it to a private worker handoff. Keep the original timer, no replay, cancellation, batch siblings, codemode and device-share hard stops. Never treat a manual device-only handoff as an exit.

**File**: `crates/jcode-app-core/src/serverless_client/worker_live_tests/background_receipts.rs` (modified, +56/-8)
```diff
@@ -7,6 +7,8 @@ use std::sync::atomic::{AtomicUsize, Ordering};
 #[derive(Clone, Copy, PartialEq)]
 enum FollowUp {
     Wait,
+    Foreground,
+    ForegroundBatch,
     WaitAfterEof,
     InspectAfterEof,
 }
@@ -73,18 +75,45 @@ impl Provider for BackgroundModel {
             ]
         };
         let events = match self.calls.fetch_add(1, Ordering::SeqCst) {
-            0 => tool(
-                "bash",
-                json!({
-                    "intent": "Wait for release", "run_in_background": true, "notify": false,
+            0 => {
+                let mut input = json!({
+                    "intent": "Wait for release", "notify": false,
                     "command": r#"test -f gate || exit 1
 echo "$JCODE_SESSION_ID" >> starts
 while [[ ! -s gate ]]; do [[ -f gate && $SECONDS -lt 25 ]] || exit 2; sleep 0.02; done
 cat gate"#,
-                }),
-            ),
+                });
+                if matches!(
+                    self.follow_up,
+                    FollowUp::Foreground | FollowUp::ForegroundBatch
+                ) {
+                    input["timeout"] = json!(50);
+                } else {
+                    input["run_in_background"] = json!(true);
+                }
+                if self.follow_up == FollowUp::ForegroundBatch {
+                    input["tool"] = json!("bash");
+                    tool(
+                        "batch",
+                        json!({"intent":"Background one subcall", "tool_calls":[input,
+                            {"tool":"bash", "command":"echo once >> checks; echo sibling-result", "intent":"Fast sibling"}
+                        ]}),
+                    )
+                } else {
+                    tool("bash", input)
+                }
+            }
             1 => {
-                let output = receipt(messages, "bash")?;
+                let output = if self.follow_up == FollowUp::ForegroundBatch {
+                    let text = receipt(messages, "batch")?;
+                    assert!(
+                        text.contains("sibling-result") && text.contains("do not rerun"),
+                        "{text}"
+                    );
+                    text
+                } else {
+                    receipt(messages, "bash")?
+                };
                 let id = output
                     .lines()
                     .find_map(|s| s.strip_prefix("Task ID: "))
@@ -142,6 +171,16 @@ async fn new_turn_preserves_adopted_bash_receipt_without_replay() -> Result<()>
     check_receipt("background-rotate", FollowUp::Wait).await
 }
 
+#[tokio::test]
+async fn short_foreground_bash_preserves_receipt_across_turns() -> Result<()> {
+    check_receipt("foreground-rotate", FollowUp::Foreground).await
+}
+
+#[tokio::test]
+async fn short_foreground_bash_in_batch_preserves_both_receipts() -> Result<()> {
+    check_receipt("foreground-batch", FollowUp::ForegroundBatch).await
+}
+
 #[tokio::test]
 async fn worker_eof_after_adopted_bash_dispatch_is_unknown_without_replay() -> Result<()> {
     check_receipt("background-eof", FollowUp::WaitAfterEof).await
@@ -176,7 +215,10 @@ async fn check_receipt(session: &str, follow_up: FollowUp) -> Result<()> {
         assert!(manager.owned_by(&scoped, id).await);
         assert!(manager.has_live_session_tasks(&scoped).await);
 
-        if follow_up != FollowUp::Wait {
+        if matches!(
+            follow_up,
+            FollowUp::WaitAfterEof | FollowUp::InspectAfterEof
+        ) {
             // A fork has its own ExecutionWorker. Drop the original provider
             // entirely and observe EOF before reconnecting or releasing bash.
             provider = provider.fork();
@@ -242,6 +284,12 @@ async fn check_receipt(session: &str, follow_up: FollowUp) -> Result<()> {
             assert!(output.contains(&format!("Task: {id}")), "{output}");
             assert!(output.contains("Status: completed"), "{output}");
             assert!(output.contains("original-worker-result"), "{output}");
+            if follow_up == FollowUp::ForegroundBatch {
+                assert_eq!(
+                    std::fs::read_to_string(workspace.path().join("checks"))?,
+                    "once\n"
+                );
+            }
             assert_eq!(model.calls.load(Ordering::SeqCst), 4);
         }
         assert_eq!(
```

**File**: `crates/jcode-app-core/src/tool/remote_exec.rs` (modified, +75/-15)
```diff
@@ -822,25 +822,46 @@ async fn client_for_once(session_id: &str) -> Result<(Arc<Client>, Option<PathBu
 /// Run one routed tool call in the execution environment.
 pub(crate) async fn execute(name: &str, input: Value, ctx: &ToolContext) -> Result<ToolOutput> {
     let start_by = if name == "bash" {
-        if input.get("run_in_background").and_then(Value::as_bool) == Some(true) {
-            return execute_background(input, ctx).await;
+        // Never make malformed input executable by overwriting its timeout.
+        let requested = input.get("timeout").filter(|t| !t.is_null());
+        anyhow::ensure!(requested.is_none_or(Value::is_u64), "invalid Bash timeout");
+        let background = input.get("run_in_background").filter(|v| !v.is_null());
+        anyhow::ensure!(
+            background.is_none_or(Value::is_boolean),
+            "invalid Bash background flag"
+        );
+        if background.and_then(Value::as_bool) == Some(true) {
+            return execute_background(input, ctx, None).await;
         }
-        let timeout_ms =
-            super::bash::foreground_timeout_ms(input.get("timeout").and_then(Value::as_u64));
+        let timeout_ms = super::bash::foreground_timeout_ms(requested.and_then(Value::as_u64));
         // Both frame writes are outside the worker's own foreground timer.
-        super::codemode::bash_start_deadline(
+        let start_by = super::codemode::bash_start_deadline(
             std::time::Duration::from_millis(timeout_ms) + BASH_WIRE_BUDGET,
-        )?
+        )?;
+        // A script must settle inside its budget. A shared device enforces a
+        // hard stop rather than a handoff. Neither may extend its timeout.
+        if start_by.is_none()
+            && reserved_worker_scope(&ctx.session_id)
+            && !sandbox::managed(&ctx.session_id)
+            && input.is_object()
+            && timeout_ms < BACKGROUND_COMMAND_TIMEOUT_MS
+        {
+            return execute_background(input, ctx, Some(timeout_ms)).await;
+        }
+        start_by
     } else {
         None
     };
     call(name, input, ctx, start_by).await
 }
 
-/// `bash` with `run_in_background`: the command runs in the foreground of the
-/// worker while the runtime's background manager owns the pending call, so
-/// `bg`, completion notices and wakeups all work without leaving the runtime.
-async fn execute_background(mut input: Value, ctx: &ToolContext) -> Result<ToolOutput> {
+/// Keep Bash in the foreground on the worker. Only the gateway can hand its
+/// receipt to a task that this session can actually inspect, wait on or cancel.
+async fn execute_background(
+    mut input: Value,
+    ctx: &ToolContext,
+    foreground_ms: Option<u64>,
+) -> Result<ToolOutput> {
     let flag =
         |key: &str, default: bool| input.get(key).and_then(Value::as_bool).unwrap_or(default);
     let wake = flag("wake", false);
@@ -864,7 +885,17 @@ async fn execute_background(mut input: Value, ctx: &ToolContext) -> Result<ToolO
         // if there was no worker when the model actually requested Bash.
         let request = submit_call("bash", input, ctx).await?;
         let session = ctx.session_id.clone();
-        tokio::spawn(async move { receive_call(request, &session).await })
+        // Keep ownership until the foreground budget expires. Moving this
+        // *same* future preserves both the issuing socket and the original
+        // reply deadline. Dropping it before adoption still sends Cancel.
+        let mut receipt = Box::pin(async move { receive_call(request, &session).await });
+        if let Some(ms) = foreground_ms
+            && let Ok(result) =
+                tokio::time::timeout(std::time::Duration::from_millis(ms), &mut receipt).await
+        {
+            return result;
+        }
+        tokio::spawn(receipt)
     } else {
         let task_ctx = ctx.clone();
         tokio::spawn(async move { call("bash", input, &task_ctx, None).await })
@@ -886,13 +917,24 @@ async fn execute_background(mut input: Value, ctx: &ToolContext) -> Result<ToolO
     } else {
         "Notifications disabled."
     };
+    let reason = match foreground_ms {
+        Some(ms) => format!(
+            "Foreground wait ended after {ms}ms. The original command's result is pending in background. Wait for this task; do not rerun the command."
+        ),
+        None => "Command started in background as requested.".into(),
+    };
     Ok(ToolOutput::new(format!(
-        "Command started in background as requested.\n\nTask ID: {}\nName: {}\n\n{}\n\n{}",
+        "{reason}\n\nTask ID: {}\nName: {display_name}\n\n{delivery}\n\n{}",
         info.task_id,
-        display_name,
-        delivery,
         super::BACKGROUND_WAIT_GUIDANCE
-    )))
+    ))
+    .with_metadata(serde_json::json!({
+        "background": true,
+        "task_id": info.task_id,
+        "display_name": display_name,
+        "timeout_promoted": foreground_ms.is_some(),
+        "foreground_timeout_ms
```

**File**: `crates/jcode-app-core/src/tool/remote_exec/delivery_tests/liveness.rs` (modified, +1/-0)
```diff
@@ -3,6 +3,7 @@ use serde_json::json;
 use tokio::time::advance;
 
 mod admission;
+mod bash;
 
 fn context(session: &str) -> ToolContext {
     ToolContext {
```

**File**: `crates/jcode-app-core/src/tool/remote_exec/delivery_tests/liveness/bash.rs` (added, +170/-0)
```diff
@@ -0,0 +1,170 @@
+use super::*;
+
+fn result(id: u64, metadata: Option<Value>) -> Frame {
+    Frame::Result {
+        id,
+        output: "from original worker".into(),
+        title: Some("command".into()),
+        metadata,
+        error: None,
+        images: vec![],
+    }
+}
+
+// Run the timer with virtual time, but let file IO and the manager's other
+// timers progress normally once the command has been handed off.
+async fn promote(session: &str, peer: &mut Peer) -> Result<(String, u64)> {
+    let ctx = context(session);
+    tokio::time::pause();
+    let mut work = std::pin::pin!(execute(
+        "bash",
+        json!({"command":"never reissue", "timeout":null, "notify":false, "wake":true}),
+        &ctx
+    ));
+    let frame = tokio::select! {
+        biased;
+        res = &mut work => panic!("no dispatch: {res:?}"),
+        frame = read(peer) => frame,
+    };
+    let Frame::Call { id, input, .. } = frame else {
+        panic!()
+    };
+    assert_eq!(input["timeout"], 600_000);
+    assert_eq!(input["run_in_background"], false);
+    advance(Duration::from_secs(120)).await;
+    tokio::time::resume();
+    let out = timeout(LIMIT, work).await??;
+    let meta = out.metadata.unwrap();
+    assert_eq!(meta["timeout_promoted"], true);
+    assert_eq!(meta["foreground_timeout_ms"], 120_000);
+    let task = meta["task_id"].as_str().unwrap().to_owned();
+    assert!(out.output.contains(&format!("Task ID: {task}")));
+    assert!(crate::background::global().owned_by(session, &task).await);
+    Ok((task, id))
+}
+
+fn clean(task: &str) {
+    let manager = crate::background::global();
+    let _ = std::fs::remove_file(manager.status_path_for(task));
+    let _ = std::fs::remove_file(manager.output_path_for(task));
+}
+
+#[tokio::test]
+async fn promotion_keeps_original_worker_and_exit_status() -> Result<()> {
+    let session = "transport::bash-promote-exit";
+    let (client, mut original) = attach(session).await;
+    let (task, id) = promote(session, &mut original).await?;
+    let (new, _replacement) = attach(session).await;
+    assert_eq!(client.pending_count(), 1);
+    send(&mut original, result(id, Some(json!({"exit_code":7})))).await;
+    let manager = crate::background::global();
+    let saved = manager.wait(&task, LIMIT, false).await.unwrap().task;
+    assert_eq!(saved.exit_code, Some(7));
+    assert!(!saved.outcome_unknown() && saved.wake && saved.notify);
+    assert_eq!(
+        std::fs::read_to_string(manager.output_path_for(&task))?,
+        "from original worker"
+    );
+    assert_eq!((client.pending_count(), new.pending_count()), (0, 0));
+    clean(&task);
+    unregister_session_worker(session).await;
+    Ok(())
+}
+
+#[tokio::test]
+async fn promotion_does_not_reset_deadline_or_wake_on_loss() -> Result<()> {
+    let session = "transport::bash-promote-clock";
+    let (client, mut peer) = attach(session).await;
+    let (task, id) = promote(session, &mut peer).await?;
+    tokio::time::pause();
+    advance(TOOL_REPLY_TIMEOUT - Duration::from_secs(119)).await;
+    assert!(matches!(read(&mut peer).await, Frame::Cancel{id:i} if i == id));
+    tokio::time::resume();
+    let manager = crate::background::global();
+    timeout(LIMIT, async {
+        loop {
+            let saved = manager.wait(&task, LIMIT, false).await.unwrap().task;
+            if saved.status != crate::bus::BackgroundTaskStatus::Running {
+                assert!(
+                    saved.outcome_unknown() && saved.notify && !saved.wake,
+                    "{saved:?}"
+                );
+                assert!(saved.error.unwrap().contains("deadline"));
+                break;
+            }
+        }
+    })
+    .await?;
+    assert_eq!(client.pending_count(), 0);
+    clean(&task);
+    unregister_session_worker(session).await;
+    Ok(())
+}
+
+#[tokio::test]
+async fn dropping_waiter_or_cancelling_task_stops_the_same_call() -> Result<()> {
+    let session = "transport::bash-promote-stop";
+    let (client, mut peer) = attach(session).await;
+    let ctx = context(session);
+    let first = {
+        let call = execute("bash", json!({"command":"stop"}), &ctx);
+        tokio::select! {
+            res = call => panic!("unexpected completion: {res:?}"),
+            frame = read(&mut peer) => frame.request_id().unwrap(),
+        }
+    };
+    assert!(matches!(read(&mut peer).await, Frame::Cancel{id} if id == first));
+    let (task, id) = promote(session, &mut peer).await?;
+    assert!(crate::background::global().cancel(&task).await?);
+    assert!(matches!(read(&mut peer).await, Frame::Cancel{id:i} if i == id));
+    assert_eq!(client.pending_count(), 0);
+    clean(&task);
+    unregister_session_worker(session).await;
+    Ok(())
+}
+
+#[tokio::test]
+async fn no_invalid_override_or_false_manual_handoff() -> Result<()> {
+    let session = "transport::bash-promotion-flags";
+    let (client, mut peer) = attach(session).await;
+    let ctx = context(session);
+ 
```

---

### Incident Patch 3: `105de5e7` (2026-12-24)
**Commit Message**: Carry per-occurrence error tracking and the operator UI on the verified aa23bc93a gateway

Exact operator and gateway subtrees from 1e35f0084 without unrelated changes in agent and desktop runtime.

**File**: `crates/jcode-serverless-tui/README.md` (modified, +44/-3)
```diff
@@ -22,17 +22,58 @@ The frame benchmark reports median and p95 times to acquire a snapshot and redra
 
 ## Sessions card
 
-`TOKENS` uses `12K↑ 840↓` for 12,000 input and 840 output tokens. Input is cyan, output is violet, and measured API estimates are gold. Missing values stay gray. K, M and B mean thousand, million and billion. Older records with only a combined measurement show `total`, never an invented split. Prompt counts in `LAST PROMPT` are red under 10, yellow under 50, green at 50 or more. `TOKENS` and `API EST $` are session totals through the last completed turn. The dollar amount estimates API-equivalent cost in USD, not an invoice, subscription charge, or AWS hosting cost. `MODEL/PROVIDER` (model first) identifies the last completed turn's route, even if earlier turns used another model. Older gateways can supply the last observed provider without a model or usage totals. A dash means unavailable, not zero. Narrow terminals hide `DIR / REPO` first so usage stays visible.
+### Track verified fixes
 
-`LAST PROMPT` is a single-line preview. A dash means the gateway did not provide a preview for that session. On small terminals the directory and then the email column are hidden to keep the prompt and route visible.
+Press **!** for **Errors**, newest first. The counters cover the last 24 hours,
+the list covers all ages, and both use only the latest recorded error per
+session. This is a review queue, not the total number of failed requests.
+Enter opens the session replay. Press **!** again to return to Sessions.
+
+In the compact Sessions column, **!** means open, **✓** resolved, **Stop** an
+explicit cancellation, **?** untracked (old gateway or unavailable resolution
+store). A dash means no recorded error. Select a row for the occurrence ID
+and, if resolved, the fix reference and when it was recorded.
+
+After verifying a fix in production, select the occurrence in Errors, press
+**R**, enter a short commit or verification note and press **Ctrl+S**. Escape
+cancels. To undo it press **R**, type `reopen`, then **Ctrl+S**. Do not paste
+credentials, prompts, or personal data. Use a single line of at most 160 UTF-8
+bytes. The note is visible to all gateway admins. Demo is read-only.
+
+For the same operations from a terminal:
+
+```sh
+dash() { jcode-serverless-tui --gateway https://runtime.jcode.sh "$@"; }
+dash --open-errors
+dash --errors
+dash --resolve-error OCCURRENCE --fix 'abc1234 verified on the production canary'
+dash --reopen-error OCCURRENCE
+```
+
+Use the unique occurrence ID printed by the listing. Administration requires
+the configured admin token and HTTPS or loopback. A stale ID or competing
+change is rejected. If a write is interrupted, read status before retrying.
+Resolution notes live outside tenant data in the gateway's private
+`gateway-error-resolutions.json`. A fix never deletes the original failure,
+authorizes a retry or changes the outcome of a command. A successful turn
+does not mark a bug fixed. A repeat gets a new ID and is open again, even if
+the session, second and text are identical.
+
+### Reading the columns
+
+`LAST ERROR` has reserved space on each row, even when the selection is elsewhere. It shows elapsed time and a message preview, or `-` if no error was reported. Select the session for a longer preview below the table. Compact headers such as `STATUS`, `EMAIL`, `PROMPT` and `PLAN` leave space for the error. `Idle ≥20s` means the available history only establishes a lower bound.
+
+`TOKENS` uses `12K↑ 840↓` for 12,000 input and 840 output tokens. Input is cyan, output is violet, and measured API estimates are gold. Missing values stay gray. K, M and B mean thousand, million and billion. Older records with only a combined measurement show `total`, never an invented split. Prompt counts in `LAST PROMPT` are red under 10, yellow under 50, green at 50 or more. `TOKENS` and `API EST $` are session totals through the last completed turn. The dollar amount estimates API-equivalent cost in USD, not an invoice, subscription charge, or AWS hosting cost. `MODEL/PROVIDER` (model first) identifies the last completed turn's route, even if earlier turns used another model. Older gateways can supply the last observed provider without a model or usage totals. A dash means unavailable, not zero. At 102 columns the table keeps email, paired versions, tokens, the API estimate, model, provider, prompt, plan and last error. Smaller windows drop optional fields before the error preview.
+
+`LAST PROMPT` is a single-line preview. A dash means the gateway did not provide a preview for that session.
 
 ## Historical billing in Runtime → Cost
 
 To opt into Cost Explorer API requests (standard API charges may apply), set all four `JCODE_SERVERLESS_BILLING_` environment variables: `ACCOUNT` (12-digit linked account), `TAG_KEY` and `TAG_VALUE` (exact, case-sensitive, unique deployment allocation tag), and `START` (known service inception, `YYYY-MM-DD`). The dashboard uses e
```

**File**: `crates/jcode-serverless-tui/src/admin.rs` (modified, +36/-0)
```diff
@@ -63,6 +63,42 @@ pub(super) fn decode_status(body: &[u8]) -> Result<super::GatewayStatusSnapshot>
     Ok(serde_json::from_str(text)?)
 }
 
+/// Mutations are explicit and one-shot. Do not forward credentials through a
+/// redirect or include an arbitrary server error body in the operator's shell.
+pub(super) fn update_resolution(base: &str, token: &str, update: &serde_json::Value) -> Result<()> {
+    let base = base.trim_end_matches('/');
+    let url = format!("{base}/v1/admin/error-resolution");
+    let mut header = HeaderValue::from_str(token).context("invalid admin header")?;
+    header.set_sensitive(true);
+    let mut response = agent(base.starts_with("https://"))
+        .post(url)
+        .header(jcode_serverless::gateway::ADMIN_TOKEN_HEADER, header)
+        .header("content-type", "application/json")
+        .config()
+        .timeout_global(Some(Duration::from_secs(5)))
+        .build()
+        .send(serde_json::to_vec(update)?)?;
+    match response.status() {
+        StatusCode::OK => {
+            let reply = response
+                .body_mut()
+                .with_config()
+                .limit(1024)
+                .read_to_vec()?;
+            anyhow::ensure!(
+                serde_json::from_slice::<serde_json::Value>(&reply)?["ok"] == true,
+                "update not confirmed, check --errors"
+            );
+            Ok(())
+        }
+        StatusCode::CONFLICT => anyhow::bail!("error or resolution changed, refresh --errors"),
+        StatusCode::BAD_REQUEST => {
+            anyhow::bail!("invalid resolution: use a short, single-line fix without credentials")
+        }
+        code => anyhow::bail!("resolution not confirmed ({code}), check --errors"),
+    }
+}
+
 fn read_into(
     gateway_url: &str,
     admin_token: Option<&str>,
```

**File**: `crates/jcode-serverless-tui/src/dashboard_tests.rs` (modified, +76/-7)
```diff
@@ -383,6 +383,70 @@ fn closed_sessions_turn_red_when_never_answered_or_failed() {
     assert_eq!(closed_status_color(Some(&row(true, None))), BAD);
 }
 
+#[test]
+fn sessions_reserve_last_error_even_when_unselected_and_other_columns_appear() {
+    use unicode_width::UnicodeWidthStr;
+    let mut snap = demo_snapshot();
+    snap.session_usage[0].last_error.as_mut().unwrap().at_unix_s = 100;
+    snap.closed_sessions[0].closed_at_unix_s = Some(100);
+    for worker in &mut snap.active_workers {
+        worker.idle_since_unix_s = Some(100);
+    }
+    let snap = Snapshot::prepare(snap);
+    let page = session_columns::SessionPage::Activity;
+    // Use the inner table width. A 102-column terminal has two border cells.
+    for width in 56..=360 {
+        let (rows, _) =
+            session_columns::render_session_rows(&snap, width, 5, page.view(1, false, 225), None);
+        let header = rows[0].to_string();
+        assert!(!header.contains('…'), "{width}: {header}");
+        let (heading_prefix, _) = header
+            .split_once("LAST ERROR")
+            .unwrap_or_else(|| panic!("{width}: {header}"));
+        let row = rows
+            .iter()
+            .find(|row| row.to_string().contains("12K↑"))
+            .unwrap();
+        let text = row.to_string();
+        assert_eq!(rows[0].width(), width, "{width}: {header}");
+        assert_eq!(row.width(), width, "{width}: {text}");
+        // Account for the spinner and ellipses in the row in terminal cells.
+        let prefix = text
+            .split_once("!2m")
+            .or_else(|| text.split_once("Open 2m"))
+            .unwrap_or_else(|| panic!("{width}: {text}"))
+            .0;
+        assert_eq!(prefix.width(), heading_prefix.width(), "{width}: {text}");
+        assert!(
+            row.spans
+                .iter()
+                .any(|s| s.style.fg == Some(BAD) && s.content.contains("409")),
+            "{width}: {text}"
+        );
+        assert!(
+            text.contains("$0.083") && text.contains("3> Run"),
+            "{width}: {text}"
+        );
+        assert!(
+            rows[2].to_string().trim_end().ends_with('-'),
+            "{width}: {}",
+            rows[2]
+        );
+        if width == 100 {
+            assert!(
+                header.starts_with("STATUS ") && header.contains("EMAIL"),
+                "{header}"
+            );
+            assert!(
+                text.contains("409: select") && text.contains("1.2.1/1.5.0-dev"),
+                "{text}"
+            );
+            assert!(rows[2].to_string().starts_with("● Idle 2m"));
+            assert!(rows.iter().any(|r| r.to_string().starts_with("Closed 2m")));
+        }
+    }
+}
+
 #[test]
 fn last_error_shows_age_and_selected_detail_even_on_narrow_terminals() {
     let mut snap = demo_snapshot();
@@ -397,13 +461,14 @@ fn last_error_shows_age_and_selected_detail_even_on_narrow_terminals() {
         assert!(rows.len() <= 5);
         if width >= 110 {
             assert!(rows[0].to_string().contains("LAST ERROR"));
-            assert!(
-                rows.iter()
-                    .any(|r| r.to_string().contains(&format!("{age} ago 409")))
-            );
+            assert!(rows.iter().any(|r| {
+                let line = r.to_string();
+                line.contains(&format!("Open {age} ago 409"))
+                    || line.contains(&format!("!{age} 409"))
+            }));
         }
         assert!(rows.last().unwrap().to_string().starts_with(&format!(
-            "Last error ({age} ago): 409: selected serverless account"
+            "Open · 0123456789ab · {age} ago: 409: selected serverless"
         )));
     }
     snap.session_usage[0].last_error = None;
@@ -420,6 +485,7 @@ fn keyboard_focus_cycles_between_sessions_and_runtime() {
     let mut view = View::default();
     let mut refresh = false;
     for (key, panel, tab) in [
+        (KeyCode::Left, Panel::Workers, "Errors"),
         (KeyCode::Left, Panel::Workers, "History"),
         (KeyCode::Tab, Panel::Runtime, "AWS Host"),
         (KeyCode::Right, Panel::Runtime, "Vault"),
@@ -466,6 +532,7 @@ fn dump_renders_cleanly_at_standard_and_narrow_widths() {
     assert_eq!(sessions_border.chars().position(|c| c == '╮'), Some(134));
     assert!(wide.contains("AWS Host"));
     let expanded = dump(&view, &state, 320, 34).unwrap();
+    assert!(expanded.contains("LAST PROMPT") && expanded.contains("LAST ERROR"));
     let worker = expanded.lines().find(|line| line.contains("12K↑")).unwrap();
     assert!(worker.contains("serverless"), "{worker}");
     let wider = dump(&view, &state, 170, 34).unwrap();
@@ -482,7 +549,8 @@ fn dump_renders_cleanly_at_standard_and_narrow_widths() {
         "12K↑ 840↓",
         "$0.083",
         "sonnet",
-        "LAST PRO",
+        "PROMPT",
+        "LAST ERROR",
         "RUNTIME/CLIENT",
         "1.2.1/1.5.0-dev",
         "PLAN TITLE",
@@ -507,7 +575,8 @@ fn dump_renders_cleanly_at_standard_and_narrow_width
```

**File**: `crates/jcode-serverless-tui/src/errors.rs` (added, +320/-0)
```diff
@@ -0,0 +1,320 @@
+//! Shared labels for Sessions and the explicit operator CLI. Nothing is
+//! resolved by elapsed time, status code, message matching or a later success.
+use super::*;
+use anyhow::ensure;
+use jcode_serverless::gateway::{SessionErrorSnapshot, SessionUsageSnapshot};
+use ratatui::style::Color;
+use serde_json::json;
+mod panel;
+pub(super) use panel::{Editor, render};
+pub(super) const TAB: usize = 7;
+
+/// False when the selected occurrence disappeared. Do not implicitly arm
+/// the unrelated replacement for a replay or operator edit.
+pub(super) fn follow(before: &Snapshot, after: &Snapshot, cursor: &mut usize) -> bool {
+    let Some(&i) = before.errors.get(*cursor) else {
+        return true;
+    };
+    let id = &before.session_usage[i]
+        .last_error
+        .as_ref()
+        .unwrap()
+        .occurrence_id;
+    if !id.is_empty()
+        && let Some(index) = after.errors.iter().position(|&j| {
+            after.session_usage[j]
+                .last_error
+                .as_ref()
+                .unwrap()
+                .occurrence_id
+                == *id
+        })
+    {
+        *cursor = index;
+        return true;
+    }
+    id.is_empty()
+}
+
+#[derive(Debug, PartialEq, Eq, Clone, Copy)]
+pub(super) enum State {
+    Open,
+    Resolved,
+    Cancelled,
+    Untracked,
+}
+
+impl State {
+    pub(super) fn of(error: &SessionErrorSnapshot) -> Self {
+        if error.resolution.is_some() {
+            Self::Resolved
+        } else if error.message == "409: turn explicitly cancelled" {
+            Self::Cancelled
+        } else if error.occurrence_id.is_empty() {
+            Self::Untracked
+        } else {
+            Self::Open
+        }
+    }
+
+    fn label(self) -> &'static str {
+        match self {
+            Self::Open => "Open",
+            Self::Resolved => "Resolved",
+            Self::Cancelled => "Cancelled",
+            Self::Untracked => "Untracked",
+        }
+    }
+
+    pub(super) fn color(self) -> Color {
+        match self {
+            Self::Open => BAD,
+            Self::Resolved => GOOD,
+            Self::Cancelled => MUTED,
+            Self::Untracked => WARN,
+        }
+    }
+}
+
+pub(super) fn cell(error: &SessionErrorSnapshot, now: u64, width: usize) -> String {
+    let age = session_columns::short_age(now, error.at_unix_s);
+    let state = State::of(error);
+    if state == State::Cancelled {
+        return format!("Stop {age}");
+    }
+    if width >= 24 {
+        format!("{} {age} ago {}", state.label(), error.message)
+    } else {
+        let symbol = match state {
+            State::Open => "!",
+            State::Resolved => "✓",
+            State::Untracked => "?",
+            State::Cancelled => unreachable!(),
+        };
+        format!("{symbol}{age} {}", error.message)
+    }
+}
+
+fn short_id(error: &SessionErrorSnapshot) -> &str {
+    error.occurrence_id.get(..12).unwrap_or("-")
+}
+
+pub(super) fn detail(error: &SessionErrorSnapshot, now: u64, width: usize) -> Line<'static> {
+    let state = State::of(error);
+    let age = session_columns::short_age(now, error.at_unix_s);
+    let label = state.label();
+    let id = short_id(error);
+    let text = if let Some(fixed) = &error.resolution {
+        let since = session_columns::short_age(now, fixed.at_unix_s);
+        format!(
+            "{label} {since} ago · {id} · {} · {age} ago: {}",
+            fixed.fix, error.message
+        )
+    } else {
+        format!("{label} · {id} · {age} ago: {}", error.message)
+    };
+    Line::from(s(clip_str(&text, width), state.color()))
+}
+
+const COMMANDS: [&str; 4] = [
+    "--errors",
+    "--open-errors",
+    "--resolve-error",
+    "--reopen-error",
+];
+
+pub(super) fn requested(args: &[String]) -> bool {
+    args.iter()
+        .any(|arg| COMMANDS.contains(&arg.as_str()) || arg == "--fix")
+}
+
+fn utc(at: u64) -> String {
+    i64::try_from(at)
+        .ok()
+        .and_then(|s| chrono::DateTime::from_timestamp(s, 0))
+        .map_or_else(|| "-".into(), |t| t.format("%F %T").to_string())
+}
+
+pub(super) fn newest(snap: &GatewayStatusSnapshot) -> Vec<usize> {
+    let mut errors: Vec<_> = snap
+        .session_usage
+        .iter()
+        .enumerate()
+        .filter_map(|(i, row)| row.last_error.as_ref().map(|_| i))
+        .collect();
+    errors.sort_by_key(|&i| {
+        std::cmp::Reverse(snap.session_usage[i].last_error.as_ref().unwrap().at_unix_s)
+    });
+    errors
+}
+
+fn report(snap: &GatewayStatusSnapshot, open_only: bool) -> String {
+    use std::fmt::Write;
+    let mut out = String::from("LAST ERROR (UTC)     OCCURRENCE   STATUS     REASON / FIX\n");
+    for i in newest(snap) {
+        let e = snap.session_usage[i].last_error.as_ref().unwrap();
+        let state = State::of(e);
+        if open_only && matches!(state, State::Resolved | State::Cancelled) {
+            continue;
+        }
+        let fix = e
+            .resolution
```

**File**: `crates/jcode-serverless-tui/src/errors/panel.rs` (added, +194/-0)
```diff
@@ -0,0 +1,194 @@
+use super::*;
+use unicode_width::UnicodeWidthStr;
+
+pub(crate) fn render(frame: &mut Frame, area: Rect, snap: &Snapshot, cursor: usize, focused: bool) {
+    if area.is_empty() {
+        return;
+    }
+    let w = area.width as usize;
+    let height = area.height as usize;
+    let now = now_unix_s();
+    let indices = &snap.errors;
+    let row = |i: usize| {
+        let usage = &snap.session_usage[i];
+        (usage, usage.last_error.as_ref().unwrap())
+    };
+    let (mut open, mut fixed, mut stopped, mut unknown) = (0, 0, 0, 0);
+    for &i in indices {
+        let (_, error) = row(i);
+        if now.saturating_sub(error.at_unix_s) >= 86400 {
+            break;
+        }
+        match State::of(error) {
+            State::Open => open += 1,
+            State::Resolved => fixed += 1,
+            State::Cancelled => stopped += 1,
+            State::Untracked => unknown += 1,
+        }
+    }
+    let mut summary = vec![
+        bold("24h ", HEADER),
+        s(format!("{open} open"), BAD),
+        s(format!(" · {fixed} resolved"), GOOD),
+        s(format!(" · {stopped} cancelled"), MUTED),
+    ];
+    if unknown > 0 {
+        summary.push(s(format!(" · {unknown} untracked"), WARN));
+    }
+    summary.push(s("  |  Latest per session · all ages below", MUTED));
+    let mut lines = vec![fit_line(summary, w)];
+    if indices.is_empty() {
+        lines.push(fit_line(vec![s("No recorded errors.", MUTED)], w));
+    } else {
+        let selected = cursor.min(indices.len() - 1);
+        let reserve = usize::from(height >= 3 && focused);
+        let body = height - 1 - reserve;
+        let start = (selected + 1).saturating_sub(body);
+        let email_width = (w / 4).min(34);
+        for (idx, &i) in indices.iter().enumerate().skip(start).take(body) {
+            let (usage, e) = row(i);
+            let state = State::of(e);
+            let age = session_columns::short_age(now, e.at_unix_s);
+            let mut cells = vec![
+                bold(format!("{:<9} ", state.label()), state.color()),
+                s(format!("{age:>4} "), MUTED),
+            ];
+            if w >= 60 {
+                let email = clip_str(snap.email(&usage.tenant_id), email_width);
+                cells.push(s(
+                    format!("{email}{}", " ".repeat(email_width + 1 - email.width())),
+                    INPUT_TINT,
+                ));
+            }
+            cells.push(s(clip_str(&e.message, w), INK));
+            let mut line = fit_line(cells, w);
+            if idx == selected && focused {
+                line = line.style(Style::default().bg(SELECTION));
+            }
+            lines.push(line);
+        }
+        if reserve > 0 {
+            lines.push(detail(row(indices[selected]).1, now, w));
+        }
+    }
+    frame.render_widget(Paragraph::new(lines), area);
+}
+
+/// Keep the displayed occurrence pinned even as newer errors arrive. Enter
+/// alone never performs a write. Only Ctrl+S saves a nonempty note or the
+/// literal confirmation to reopen an already resolved error.
+pub(crate) struct Editor {
+    snap: Arc<Snapshot>,
+    index: usize,
+    url: String,
+    input: String,
+}
+
+impl Editor {
+    pub(crate) fn start(state: &DashboardState, cursor: usize) -> Result<Self> {
+        ensure!(!state.demo, "Demo is read-only");
+        ensure!(state.last_error.is_none(), "Refresh stale status first");
+        let snap = state.snapshot.clone().context("Waiting for status")?;
+        let index = *snap.errors.get(cursor).context("No selected error")?;
+        let e = snap.session_usage[index].last_error.as_ref().unwrap();
+        ensure!(
+            !e.occurrence_id.is_empty(),
+            "Resolution tracking unavailable"
+        );
+        ensure!(
+            State::of(e) != State::Cancelled,
+            "Explicit stop, not an open error"
+        );
+        Ok(Self {
+            snap,
+            index,
+            url: endpoint(&state.gateway_url)?,
+            input: String::new(),
+        })
+    }
+
+    fn error(&self) -> &SessionErrorSnapshot {
+        self.snap.session_usage[self.index]
+            .last_error
+            .as_ref()
+            .unwrap()
+    }
+
+    pub(crate) fn prompt(&self, width: usize) -> String {
+        let label = if self.input.len() > 160 {
+            "Over 160 bytes"
+        } else if self.error().resolution.is_some() {
+            "Type reopen"
+        } else {
+            "Verified fix"
+        };
+        let prefix = if width >= 52 {
+            format!("{label} {}: ", short_id(self.error()))
+        } else {
+            format!("{label}: ")
+        };
+        let mut text = self.input.as_str();
+        let space = width.saturating_sub(prefix.width() + 1);
+        while text.width() > space {
+            text = &text[text.chars().next().unwrap().len_utf8()..];
+        }
+        clip_str(&format!("{prefix}{text}▏"), width)
+    }
+
+    pub(crate) 
```

**File**: `crates/jcode-serverless-tui/src/errors/tests.rs` (added, +225/-0)
```diff
@@ -0,0 +1,225 @@
+use super::*;
+use jcode_serverless::gateway::ErrorResolution;
+
+#[test]
+fn ambiguous_targets_and_missing_note_never_reach_network() {
+    for s in [
+        "--errors --gateway a --gateway b",
+        "--errors --admin-token a --admin-token b",
+        "--resolve-error 0123456789ab --fix --logs",
+        "--resolve-error 0123456789ab --fix --errors",
+        "--resolve-error --demo --fix note",
+        "--reopen-error --gateway a",
+    ] {
+        let args: Vec<String> = s.split_whitespace().map(str::to_owned).collect();
+        assert!(parse(&args).is_err(), "{s}");
+    }
+}
+
+#[test]
+fn selection_follows_the_occurrence_across_arrivals_and_hidden_tab_changes() {
+    let mut data = demo_snapshot();
+    let old = Snapshot::prepare(data.clone());
+    let mut row = data.session_usage[0].clone();
+    let e = row.last_error.as_mut().unwrap();
+    e.occurrence_id = "aaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaa".into();
+    e.at_unix_s += 100;
+    data.session_usage.push(row);
+    let new = Snapshot::prepare(data);
+    let mut view = View::default();
+    view.on_key(KeyCode::Char('!'), KeyModifiers::NONE, &mut false);
+    assert!(follow(&old, &new, &mut view.cursor[0]));
+    assert!(!follow(&new, &old, &mut 0));
+    assert_eq!(view.cursor[0], 1);
+    view.on_key(KeyCode::Tab, KeyModifiers::NONE, &mut false);
+    view.on_key(KeyCode::Char('!'), KeyModifiers::NONE, &mut false);
+    assert_eq!((view.focus, view.tabs[0]), (Panel::Workers, TAB));
+    view.cursor[0] = 10;
+    view.on_key(KeyCode::Char('e'), KeyModifiers::NONE, &mut false);
+    assert_eq!(view.cursor[0], 0);
+}
+
+#[test]
+fn errors_tab_follows_latest_occurrence_not_last_success_or_row_order() {
+    let mut snap = demo_snapshot();
+    let now = now_unix_s();
+    for (i, message) in [
+        "409: turn explicitly cancelled",
+        "502: older",
+        "502: newest 界",
+    ]
+    .into_iter()
+    .enumerate()
+    {
+        let mut row = snap.session_usage[0].clone();
+        row.session_id = format!("s{i}");
+        row.last_error = Some(SessionErrorSnapshot {
+            message: message.into(),
+            at_unix_s: now - [60, 90000, 3][i],
+            occurrence_id: format!("{:032x}", i + 1),
+            resolution: (i == 2).then(fixed),
+        });
+        snap.session_usage.push(row);
+    }
+    let state = DashboardState {
+        snapshot: Some(Snapshot::prepare(snap)),
+        gateway_url: "http://127.0.0.1:8788".into(),
+        ..Default::default()
+    };
+    let mut view = View::default();
+    view.on_key(KeyCode::Char('!'), KeyModifiers::NONE, &mut false);
+    assert_eq!(view.tabs[0], TAB);
+    for w in [32, 60, 80, 102, 170] {
+        let screen = dump(&view, &state, w, 24).unwrap();
+        assert!(screen.contains("Errors"));
+        assert!(screen.contains("1 open · 1 resolved"), "{screen}");
+        assert!(screen.contains("Resolved"));
+        if w >= 80 {
+            assert!(screen.find("newest").unwrap() < screen.find("older").unwrap());
+            assert!(screen.contains("1 cancelled") && screen.contains("abc1234"));
+        }
+    }
+    let ctrl_s = event::KeyEvent::new(KeyCode::Char('s'), KeyModifiers::CONTROL);
+    let key = |ch| event::KeyEvent::new(KeyCode::Char(ch), KeyModifiers::NONE);
+    assert!(Editor::start(&state, 1).is_err()); // stop
+    let mut reopen = Editor::start(&state, 0).unwrap();
+    assert!(reopen.prompt(80).contains("reopen"));
+    assert!(!reopen.edit(ctrl_s));
+    for c in "reopen".chars() {
+        assert!(!reopen.edit(key(c)));
+    }
+    assert!(reopen.edit(ctrl_s));
+    let mut resolve = Editor::start(&state, 2).unwrap();
+    assert!(resolve.prompt(80).contains("0123456789ab"));
+    assert!(!resolve.edit(ctrl_s));
+    assert!(!resolve.edit(key('a')));
+    assert!(!resolve.edit(event::KeyEvent::new(KeyCode::Enter, KeyModifiers::NONE)));
+    assert!(resolve.edit(ctrl_s));
+    for _ in 0..53 {
+        resolve.edit(key('界'));
+    }
+    assert!(resolve.prompt(32).ends_with("界▏"));
+    resolve.edit(key('x'));
+    assert!(resolve.prompt(48).contains("Over 160 bytes"));
+    assert!(!resolve.edit(ctrl_s));
+    view.on_key(KeyCode::Char('!'), KeyModifiers::NONE, &mut false);
+    assert_eq!(view.tabs[0], 0);
+}
+
+fn fixed() -> ErrorResolution {
+    ErrorResolution {
+        at_unix_s: 200,
+        fix: "abc1234: verified 界".into(),
+    }
+}
+
+#[test]
+fn fixes_and_recurrence_render_in_the_same_narrow_column() {
+    use unicode_width::UnicodeWidthStr;
+    let mut snap = demo_snapshot();
+    for (id, resolution, symbol, label, fg) in [
+        ("0123456789abcdef0123456789abcdef", None, "!", "Open", BAD),
+        (
+            "0123456789abcdef0123456789abcdef",
+            Some(fixed()),
+            "✓",
+            "Resolved",
+            GOOD,
+        ),
+        ("fedcba9876543210fedcba9876543210", None, "!", "Open", BAD),
+        ("", None, "?", "Untracked", WARN),
+    ] {
+        let e = sn
```

**File**: `crates/jcode-serverless-tui/src/idle.rs` (modified, +26/-11)
```diff
@@ -1,4 +1,5 @@
-use super::{Snapshot, WorkerSnapshot, fmt_uptime};
+use super::{Snapshot, WorkerSnapshot, fmt_uptime, session_columns::short_age};
+use unicode_width::UnicodeWidthStr;
 
 #[derive(Default)]
 pub(super) struct Clock {
@@ -13,28 +14,42 @@ impl Clock {
         self.attached = Some(self.attached.map_or(at, |prev| prev.min(at)));
     }
 
-    pub fn label(&self, snap: &Snapshot, turn: Option<usize>, now: u64) -> String {
+    pub fn label(&self, snap: &Snapshot, turn: Option<usize>, now: u64, width: usize) -> String {
+        let label = |since, lower_bound| {
+            let (long, short) = if lower_bound {
+                ("● Idle for at least ", "Idle ≥")
+            } else {
+                ("● Idle for ", "● Idle ")
+            };
+            if width > long.width() {
+                let age = fmt_uptime(now.saturating_sub(since));
+                let prefix = if long.width() + age.len() <= width {
+                    long
+                } else {
+                    short
+                };
+                if prefix.width() + age.len() <= width {
+                    return format!("{prefix}{age}");
+                }
+            }
+            format!("{short}{}", short_age(now, since))
+        };
         if let Some(t) = self.idle_since {
-            return format!("● Idle for {}", fmt_uptime(now.saturating_sub(t)));
+            return label(t, false);
         }
         let last = turn.map(|i| snap.recent_turns[i].at_unix_s);
-        let Some(mut since) = last.max(self.attached) else {
+        let Some(since) = last.max(self.attached) else {
             return "● Idle".into();
         };
         // Legacy gateways may have evicted a more recent completion from their rolling history.
-        let mut qualifier = "";
         if last.is_none() && snap.total_turns > snap.recent_turns.len() as u64 {
             let Some(oldest) = snap.oldest_turn else {
                 return "● Idle".into();
             };
             if since < oldest {
-                since = oldest;
-                qualifier = "at least ";
+                return label(oldest, true);
             }
         }
-        format!(
-            "● Idle for {qualifier}{}",
-            fmt_uptime(now.saturating_sub(since))
-        )
+        label(since, false)
     }
 }
```

**File**: `crates/jcode-serverless-tui/src/main.rs` (modified, +48/-2)
```diff
@@ -10,6 +10,7 @@ mod aws;
 use aws::AwsHostStatus;
 mod billing;
 mod cost;
+mod errors;
 mod idle;
 mod onboarding;
 mod onboarding_dash;
@@ -52,11 +53,15 @@ const HELP: &str = "Jcode Serverless Runtime Dashboard (jcode-serverless-tui)
 
   jcode-serverless-tui [--gateway URL]   live dashboard (default http://127.0.0.1:8788)
   jcode-serverless-tui --logs [-f]      print gateway logs via the admin API (no AWS login)
+  jcode-serverless-tui --errors         latest error per session, newest first (UTC)
+  jcode-serverless-tui --open-errors    exclude resolved errors and explicit stops
+  jcode-serverless-tui --resolve-error ID --fix NOTE    record a verified fix
+  jcode-serverless-tui --reopen-error ID                undo a resolution
   jcode-serverless-tui --sandbox        read-only sandbox dashboard (jcode-sandbox-tui)
   jcode-serverless-tui --demo            run with realistic demo telemetry
   jcode-serverless-tui --dump [WxH]      print one frame as plain text and exit (default 120x34)
 
-Keys: tab panel · left/right tab · up/down row · enter view session · z zoom · u accounts · e environments · r refresh · q quit";
+Keys: tab panel · left/right tab · up/down row · enter view session · ! errors · R resolve/reopen in Errors · z zoom · u accounts · e environments · r refresh · q quit";
 
 mod panel;
 pub use panel::Panel;
@@ -110,14 +115,26 @@ impl View {
             KeyCode::Up | KeyCode::Char('k') => self.move_cursor(-1),
             KeyCode::Down | KeyCode::Char('j') => self.move_cursor(1),
             KeyCode::Char('u') => {
+                if self.tabs[0] == errors::TAB {
+                    self.cursor[0] = 0;
+                }
                 self.focus = Panel::Workers;
                 self.tabs[0] = if self.tabs[0] == 4 { 0 } else { 4 };
             }
             KeyCode::Char('e') => {
+                if self.tabs[0] == errors::TAB {
+                    self.cursor[0] = 0;
+                }
                 self.focus = Panel::Workers;
                 self.tabs[0] = if self.tabs[0] == 5 { 0 } else { 5 };
             }
             KeyCode::Char('z') => self.zoom = !self.zoom,
+            KeyCode::Char('!') => {
+                let from_errors = self.focus == Panel::Workers && self.tabs[0] == errors::TAB;
+                self.focus = Panel::Workers;
+                self.tabs[0] = if from_errors { 0 } else { errors::TAB };
+                self.cursor[0] = 0;
+            }
             KeyCode::Char('r') => *refresh = true,
             _ => {}
         }
@@ -256,6 +273,8 @@ pub fn demo_snapshot() -> GatewayStatusSnapshot {
             last_error: Some(jcode_serverless::gateway::SessionErrorSnapshot {
                 message: "409: selected serverless account is not in the uploaded vault".into(),
                 at_unix_s: now.saturating_sub(125),
+                occurrence_id: "0123456789abcdef0123456789abcdef".into(),
+                resolution: None,
             }),
             client_version: Some("1.5.0-dev".into()),
             client_os: Some("linux".into()),
@@ -542,7 +561,14 @@ fn render_workers(
     state: &DashboardState,
     viewport: &mut session_columns::Viewport,
 ) -> bool {
-    let block = panel_block(Panel::Workers, view);
+    let block = if area.width < 88 && view.tabs[0] == errors::TAB {
+        card(
+            vec![bold("Errors", ACCENT), s(" · ! sessions", MUTED)],
+            view.focus == Panel::Workers,
+        )
+    } else {
+        panel_block(Panel::Workers, view)
+    };
     let inner = block.inner(area);
     frame.render_widget(block, area);
     let w = inner.width as usize;
@@ -558,6 +584,10 @@ fn render_workers(
     };
 
     let height = inner.height.saturating_sub(1) as usize;
+    if tab == errors::TAB {
+        errors::render(frame, inner, snap, cursor, focused);
+        return false;
+    }
     if tab == 6 {
         history::render(frame, inner, snap, &state.history, cursor, focused);
         return false;
@@ -967,13 +997,29 @@ fn render_runtime(frame: &mut Frame, area: Rect, view: &View, state: &DashboardS
 
 fn render_footer(frame: &mut Frame, area: Rect, view: &View) {
     let w = area.width as usize;
+    if view.focus == Panel::Workers && view.tabs[0] == errors::TAB {
+        let line = fit_line(
+            vec![
+                bold("R", HEADER),
+                s(
+                    " resolve/reopen · Enter replay · ! sessions · j/k row · z zoom · r refresh · q quit",
+                    MUTED,
+                ),
+            ],
+            w,
+        );
+        frame.render_widget(Paragraph::new(line), area);
+        return;
+    }
     let zoom_label = if view.zoom { "unzoom" } else { "zoom" };
     let line = fit_line(
         vec![
             bold("u", HEADER),
             s(" accounts · ", MUTED),
             bold("e", HEADER),
             s(" env · ", MUTED),
+            bold("!", HEADER),
+            s(" errors · ", MUTED),
             bold("tab", HEADER),
             s("
```

#### Recent Merged Pull Requests:
- **PR #2831** (closed): fix(command-risk): treat globs under protected paths as catastrophic (@mpfaffenberger)
- **PR #2786** (closed): Retry a concurrent hosted leaf create and sort enumerated session ids (@alecuba16)
- **PR #2775** (closed): fix: honor effort config for openai-compatible models from config (@alecuba16)
- **PR #2759** (closed): fix: wait for the composer prompt in cloud acceptance readiness (@alecuba16)
- **PR #2723** (closed): feat(tui): open /btw in a small side window like Claude Code (@benm-stm)
- **PR #2720** (closed): feat(providers): configurable request headers (@alecuba16)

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

## X. Serialize HOME overrides in the Bash pre-dispatch regression tests

**RULE**:
When implementing operations in `crates/jcode-app-core/src/tool/bash_tests.rs`, engineers MUST enforce rigorous boundary validation, safe state transitions, and memory/concurrency invariants as established by production defect remediation in 1jehuang/jcode. All inputs crossing module boundaries must be explicitly verified before state persistence.

**WHY**:
Prevents defects observed in production commit `5f67e8f6`: Serialize HOME overrides in the Bash pre-dispatch regression tests. Unvalidated execution paths cause runtime exceptions, race conditions, and silent state corruption under concurrent workloads.

**WHEN TO APPLY**:
Subsystems managing Rust data structures, boundary deserialization, API parsing, or resource lifecycles matching `crates/jcode-app-core/src/tool/bash_tests.rs`.

**VERIFIED IMPLEMENTATION PATTERN**:
```rust
// Verified production-grade fix pattern:
fn assert_home_deletion_refused(background: bool) {
    // The foreground and background cases run in parallel, but HOME is a
    // process-wide overlay. Keep it stable until the dispatch decision.
    let _lock = crate::storage::lock_test_env();
    let _home = jcode_env::EnvVarGuard::set("HOME", &home);
    let result = tokio::runtime::Builder::new_current_thread()
        .enable_all()
        .build()
        .unwrap()
        .block_on(BashTool::new().execute(
            json!({"command": format!("rm -rf {home}"), "run_in_background": background}),
        ));
#[test]
fn bash_refuses_to_delete_the_home_directory() {
    // The #604 incident, at the real tool boundary.
    assert_home_deletion_refused(false);
}

#[test]
fn indirect_dispatch_paths_cannot_bypass_the_gate() {
    assert_home_deletion_refused(true);
```

**NEGATIVE CONSTRAINT**:
```rust
// Induced defect failure mode:
#[tokio::test]
async fn bash_refuses_to_delete_the_home_directory() {
    // The #604 incident, at the real tool boundary.
    let previous = jcode_env::var("HOME").ok();
    // SAFETY: single-threaded test setup; restored below.
    jcode_env::set_var("HOME", &home);
    let result = BashTool::new()
        .execute(
            serde_json::json!({ "command": format!("rm -rf {home}") }),
        )
        .await;

    match previous {
        Some(value) => jcode_env::set_var("HOME", value),
        None => jcode_env::remove_var("HOME"),
    }
#[tokio::test]
async fn indirect_dispatch_paths_cannot_bypass_the_gate() {
    let temp = tempfile::tempdir().expect("temp home");
    let home = temp.path().to_string_lossy().to_string();
    let previous = jcode_env::var("HOME").ok();
    // SAFETY: single-threaded test setup; restored below.
    jcode_env::set_var("HOME", &home);
    let canary = temp.path().join("precious.txt");
    std::fs::write(&canary, "user data").expect("canary");

    let result = BashTool::new()
        .execute(
            serde_json::json!({
                "command": format!("rm -rf {home}"),
                "run_in_background": true,
            }),
        
```

**VERIFICATION METHOD**:
Automated regression test asserting that input states reproducing defect `5f67e8f6` are properly handled with clean fallback behavior.


## 3. Application to AI-Builder-Brain Project Construction
- **Applied Blueprints**: `astro-tailwind-v4`, `fullstack-ai-saas`, `universal-native-factory`
- **Regression Shield**: Prevents architectural drift across construction cycles.
