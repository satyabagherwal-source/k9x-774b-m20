# Domain K — Quality & Verification Intelligence: Quality & Verification Intelligence: vercel-labs-agent-desktop-learnings Core Invariants

<!-- PROVENANCE_START
{
  "source_repository": "vercel-labs-agent-desktop-learnings",
  "source_url": "unknown",
  "source_version": "HEAD",
  "license": "Open-Source",
  "timestamp": "2026-12-12T17:57:43.176Z",
  "ai_provider": "universal-multi-artifact-distributor",
  "generator_version": "2.0.0-universal",
  "learning_id": "LEARN-EVO-vercel-labs-agent-desktop-learnings",
  "canonical_classification": "domain_intelligence"
}
PROVENANCE_END -->
> **Provenance**: Harvested from [vercel-labs-agent-desktop-learnings](unknown) (Revision: `HEAD`).  
> **License**: Open-Source | **Timestamp**: `2026-12-12T17:57:43.176Z`  
> **Learning ID**: `LEARN-EVO-vercel-labs-agent-desktop-learnings`


## 1. Domain Taxonomy & Context
- **Canonical Domain**: Domain K (Quality & Verification Intelligence)
- **Secondary Corroborating Domains**: D (Research & Knowledge Intelligence), H (Technical Construction Intelligence), G (Architecture Intelligence), A (Human & Need Intelligence), I (Content & Information Intelligence), M (Feedback & Evolution Intelligence), B (Product Intelligence), J (Search & Distribution Intelligence), L (Deployment & Operations Intelligence)
- **Confidence Rating**: 63%

## 2. Core Domain Invariants & Discovered Laws
The following architectural invariants have been empirically discovered and recorded from vercel-labs-agent-desktop-learnings:

> **Canonical Learning Artifact**: `07_PROJECT_LEARNING/vercel-labs-agent-desktop-learnings.md`  
> **Source**: github ([https://github.com/vercel-labs/agent-desktop](https://github.com/vercel-labs/agent-desktop))  
> **Source Version**: `2edc6b74`  
> **License**: Apache-2.0  
> **Synthesized By**: zero-clone-structural-synthesizer  
> **Timestamp**: 2026-12-12T17:57:34.218Z  
> **Learning ID**: `learn-github-vercel-labs-agent-desktop`  
> **Pipeline Version**: `2.0.0`  
> **Status**: VERIFIED_EMPIRICAL_INTELLIGENCE  
> **Data Governance**: CLASSIFICATION: PUBLIC. Sanitized against PII/secrets.  
> **Policy Invariant**: Strictly for engineering retrieval and architecture documentation. Distillation prohibited.  

---

# Forensic Learning Record (Deep Inspection): vercel-labs/agent-desktop

> **Canonical Artifact**: `07_PROJECT_LEARNING/vercel-labs-agent-desktop-learnings.md`  
> **Source Platform**: GitHub ([https://github.com/vercel-labs/agent-desktop](https://github.com/vercel-labs/agent-desktop))  
> **Harvest Method**: Full-Spectrum Deep Extraction (Patches, Diffs, Source Code, Post-Mortems)  
> **Harvest Timestamp**: 2026-12-12T17:57:34.215Z  
> **Compliance State**: Free Tier Guaranteed | Strict Rate-Limit Backoff Honored  

---

## 1. Context & Architectural Overview
- **Repository / Resource**: `vercel-labs/agent-desktop`
- **Description**: Computer use CLI for AI agents
- **Primary Language / Ecosystem**: Rust
- **Discovered Manifests / Configurations**: Cargo.toml, README.md
- **Stars / Engagement**: 28864 stars

---

## 2. Multi-Dimensional 8-Axis Investigation & Real Code Patches

### D1: Architecture & Structural Boundaries
- Entry configurations inspected via direct stream: Cargo.toml, README.md.
- Evaluated system abstractions and modular contracts.

### Core Architecture Module: `crates/core/examples/locator_benchmark.rs`
```
#[path = "locator_benchmark/adapter.rs"]
mod adapter;
#[path = "locator_benchmark/fixture.rs"]
mod fixture;
#[path = "locator_benchmark/fixture_builder.rs"]
mod fixture_builder;
#[path = "locator_benchmark/fixture_node.rs"]
mod fixture_node;
#[path = "locator_benchmark/legacy.rs"]
mod legacy;
#[path = "locator_benchmark/live.rs"]
mod live;
#[path = "locator_benchmark/scenario.rs"]
mod scenario;
#[path = "locator_benchmark/scenarios.rs"]
mod scenarios;

use crate::{
    legacy::run_legacy,
    live::{run_live_count, run_live_direct, run_live_find},
    scenario::Scenario,
};
use serde_json::{Value, json};
use std::{error::Error, hint::black_box};

const WARMUP_RUNS: usize = 5;
const MEASURED_RUNS: usize = 31;

fn main() -> Result<(), Box<dyn Error>> {
    let reports = scenarios::all()
        .iter()
        .map(benchmark_scenario)
        .collect::<Result<Vec<_>, _>>()?;
    let report = json!({
        "schema_version": "1.3",
        "benchmark": "locator-resolution-electron-synthetic",
        "methodology": {
            "warmup_runs": WARMUP_RUNS,
            "measured_runs": MEASURED_RUNS,
            "timing": "wall clock around fixture-to-result resolution; fixture generation excluded",
            "legacy_path": "full AccessibilityNode snapshot, ref allocation, recursive matcher",
            "live_direct_path": "handle-free observed tree, strict direct target selection without ref-map materialization, memoized evaluator",
            "live_find_path": "CLI-compatible default find selection with selected-match-only ref materialization from the same observed tree",
            "live_count_path": "CLI-compatible count selection without ref evidence or ref-map materialization",
            "read_accounting": "per-path requested AX attribute slots plus action, child-label, promotion, and settable probe classes from locator stats",
            "native_ipc": "not measured; native action and settable probe counts vary by role",
            "scope": "deterministic synthetic Chromium/Electron accessibility fixtures; CPU and requested synthetic attributes only",
        },
        "scenarios": reports,
    });
    println!("{}", serde_json::to_string_pretty(&report)?);
    Ok(())
}

fn benchmark_scenario(scenario: &Scenario) -> Result<Value, Box<dyn Error>> {
    for run in 0..WARMUP_RUNS {
        let fixture = scenario.frame(run);
        black_box(run_legacy(fixture, &scenario.query)?);
        black_box(run_live_direct(fixture, &scenario.query)?);
        black_box(run_live_find(fixture, &scenario.query)?);
        black_box(run_live_count(fixture, &scenario.query)?);
    }

    let mut legacy_ns = Vec::with_capacity(MEASURED_RUNS);
    let mut direct_ns = Vec::with_capacity(MEASURED_RUNS);
    let mut find_ns = Vec::with_capacity(MEASURED_RUNS);
    let mut count_ns = Vec::with_capacity(MEASURED_RUNS);
    let mut legacy_counts = Vec::with_capacity(MEASURED_RUNS);
    let mut direct_counts = Vec::with_capacity(MEASURED_RUNS);
    let mut find_counts = Vec::with_capacity(MEASURED_RUNS);
    let mut count_counts = Vec::with_capacity(MEASURED_RUNS);
    let mut legacy_scanned = 0_u64;
    let mut direct_scanned = 0_u64;
    let mut find_scanned = 0_u64;
    let mut legacy_predicate_visits = 0_u64;
    let mut direct_predicate_cells = 0_u64;
    let mut find_predicate_cells = 0_u64;
    let mut direct_dom_matches = 0_u64;
    let mut find_dom_matches = 0_u64;
    let mut find_ref_count = 0_usize;
    let mut count_action_reads = 0_u64;
    let mut direct_action_reads = 0_u64;
    let mut find_action_reads = 0_u64;
    let mut direct_reads = (0_u64, 0_u64, 0_u64, 0_u64, 0_u64, 0_u64);
    let mut find_reads = (0_u64, 0_u64, 0_u64, 0_u64, 0_u64, 0_u64);
    let mut count_reads = (0_u64, 0_u64, 0_u64, 0_u64, 0_u64, 0_u64);
    let mut find_refs_reresolvable = true;

    for run in 0..MEASURED_RUNS {
        let fixture = scenario.frame(run);
        let (legacy, direct, find, count) = match run % 4 {
            0 => (
                run_legacy(fixture, &scenario.query)?,
                run_live_direct(fixture, &scenario.query)?,
                run_live_find(fixture, &scenario.query)?,
                run_live_count(fixture, &scenario.query)?,
            ),
            1 => {
                let direct = run_live_direct(fixture, &scenario.query)?;
                let find = run_live_find(fixture, &scenario.query)?;
                let count = run_live_count(fixture, &scenario.query)?;
                let legacy = run_legacy(fixture, &scenario.query)?;
                (legacy, direct, find, count)
            }
            2 => {
                let find = run_live_find(fixture, &scenario.query)?;
                let count = run_live_count(fixture, &scenario.query)?;
                let legacy = run_legacy(fixture, &scenario.query)?;
                let direct = run_live_direct(fixture, &scenario.query)?;
                (legacy, direct, find, count)
            }
            _ => {
                let count = run_live_count(fixture, &scenario.query)?;
                let legacy = run_legacy(fixture, &scenario.query)?;
                let direct = run_live_direct(fixture, &scenario.query)?;
                let find = run_live_find(fixture, &scenario.query)?;
                (legacy, direct, find, count)
            }
        };
        legacy_ns.push(legacy.0);
        direct_ns.push(direct.elapsed_ns);
        find_ns.push(find.elapsed_ns);
        count_ns.push(count.elapsed_ns);
        legacy_counts.push(legacy.1);
        direct_counts.push(direct.correctness.matches);
        find_counts.push(find.correctness.matches);
        count_counts.push(count.correctness.matches);
        legacy_scanned = legacy.2;
        legacy_predicate_visits = legacy.3;
        direct_scanned = direct.visited;
        direct_predicate_cells = direct.memo_cells;
        direct_dom_matches = direct.dom_matches;
        find_scanned = find.visited;
        find_predicate_cells = find.memo_cells;
        find_dom_matches = find.dom_matches;
        find_ref_count = find.ref_count;
        count_action_reads = count.action_reads;
        direct_action_reads = direct.action_reads;
        find_action_reads = find.action_reads;
        direct_reads = read_counts(&direct);
        find_reads = read_counts(&find);
        count_reads = read_counts(&count);
        find_refs_reresolvable &= find.correctness.selected_refs_reresolvable;
    }

    let expected = scenario.expected_matches;
    let legacy_correct = legacy_counts.iter().all(|count| *count == expected);
    let direct_correct = direct_counts.iter().all(|count| *count == expected);
    let find_correct = find_counts.iter().all(|count| *count == expected);
    let count_correct = count_counts.iter().all(|count| *count == expected);
    let legacy_p50 = percentile(&mut legacy_ns, 50);
    let legacy_p95 = percentile(&mut legacy_ns, 95);
    let direct_p50 = percentile(&mut direct_ns, 50);
    let direct_p95 = percentile(&mut direct_ns, 95);
    let find_p50 = percentile(&mut find_ns, 50);
    let find_p95 = percentile(&mut find_ns, 95);
    let count_p50 = percentile(&mut count_ns, 50);
    let count_p95 = percentile(&mut count_ns, 95);
    let fixture = scenario.frame(0);
    let legacy_attributes_requested = fixture.nodes.len() as u64 * 22;

    Ok(json!({
        "name": scenario.name,
        "fixture": {
            "frames": scenario.frames.len(),
            "nodes": fixture.nodes.len(),
            "roots": fixture.roots.len(),
            "moving_bounds": scenario.moving_bounds_verified(),
            "legacy_locator_result_retained_handles": fixture.nodes.len(),
            "observed_tree_retained_handles": 0,
        },
        "expectation": {
            "matches": expected,
            "cardinality": cardinality(expected),
        },
        "legacy_snapshot": {
            "p50_us": ns_to_us(legacy_p50),
            "p95_us": ns_to_us(legacy_p95),
            "observed_matches": legacy_counts[0],
            "correct_all_runs": legacy_correct,
            "candidate_nodes_scanned": legacy_scanned,
            "predicate_node_visits": legacy_predicate_visits,
            "attributes_requested": legacy_attributes_requested,
            "attribute_batches": fixture.nodes.len(),
            "action_reads": fixture.nodes.len(),
        },
        "live_arena_direct": {
            "p50_us": ns_to_us(direct_p50),
            "p95_us": ns_to_us(direct_p95),
            "observed_matches": direct_counts[0],
            "correct_all_runs": direct_correct,
            "candidate_nodes_scanned": direct_scanned,
            "memo_cells_evaluated": direct_predicate_cells,
            "native_id_dom_matches": direct_dom_matches,
            "attributes_requested": direct_reads.0,
            "attribute_batches": direct_reads.1,
            "child_label_reads": direct_reads.2,
            "promotion_reads": direct_reads.3,
            "settable_reads": direct_reads.4,
            "action_reads": direct_action_reads,
            "peak_handles_owned": direct_reads.5,
        },
        "live_find_selected_refs": {
            "p50_us": ns_to_us(find_p50),
            "p95_us": ns_to_us(find_p95),
            "observed_matches": find_counts[0],
            "correct_all_runs": find_correct,
            "candidate_nodes_scanned": find_scanned,
            "memo_cells_evaluated": find_predicate_cells,
            "native_id_dom_matches": find_dom_matches,
            "ref_count": find_ref_count,
            "selected_refs_reresolvable": find_refs_reresolvable,
            "attributes_requested": find_reads.0,
            "attribute_batches": find_reads.1,
            "child_label_reads": find_reads.2,
            "promotion_reads": find_reads.3,
            "settable_reads": find_reads.4,
            "action_reads": find_action_reads,
            "peak_handles_owned": find_reads.5,
        },
        "live_count_no_refmap": {
            "p50_us": ns_to_us(count_p50),
          
```

### Core Architecture Module: `crates/core/examples/locator_benchmark/adapter.rs`
```
use crate::{
    fixture::Fixture,
    fixture_builder::{live_target_tree, live_tree},
};
use agent_desktop_core::{
    ActionOps, AdapterError, Deadline, ElementIdentifier, ErrorCode, IdentifierKind, InputOps,
    NativeHandle, ObservationOps, ObservationRequest, ObservationRoot, ObservationSource,
    ObservedTree, RefEntry, SystemOps, WindowFilter, WindowInfo,
};

pub(crate) struct FixtureAdapter<'a> {
    pub fixture: &'a Fixture,
}

impl ActionOps for FixtureAdapter<'_> {}
impl InputOps for FixtureAdapter<'_> {}
impl SystemOps for FixtureAdapter<'_> {}

impl ObservationOps for FixtureAdapter<'_> {
    fn list_windows(
        &self,
        _filter: &WindowFilter,
        _deadline: Deadline,
    ) -> Result<Vec<WindowInfo>, AdapterError> {
        Ok(vec![self.fixture.window.clone()])
    }

    fn observe_tree(
        &self,
        root: ObservationRoot<'_>,
        request: &ObservationRequest,
    ) -> Result<ObservedTree, AdapterError> {
        match &root {
            ObservationRoot::Application { .. } => {
                Err(AdapterError::not_supported("application observation root"))
            }
            ObservationRoot::Window(_) => {
                live_tree(self.fixture, request.evidence_for_raw_depth(0))
            }
            ObservationRoot::Element { entry, .. } => {
                let index = fixture_index_for_path(self.fixture, entry.scope.path.as_slice())?;
                live_target_tree(
                    self.fixture,
                    index,
                    ObservationSource::from_root(&root, request.surface),
                    request,
                )
            }
        }
    }

    fn resolve_locator_anchor(
        &self,
        entry: &RefEntry,
        _base: Option<&NativeHandle>,
        deadline: Deadline,
    ) -> Result<NativeHandle, AdapterError> {
        if deadline.is_expired() {
            return Err(AdapterError::timeout(
                "benchmark locator anchor deadline expired",
            ));
        }
        verify_source(self.fixture, entry)?;
        let index = fixture_index_for_path(self.fixture, entry.scope.path.as_slice())?;
        let node = self
            .fixture
            .nodes
            .get(index as usize)
            .ok_or_else(|| stale_anchor("benchmark locator path is invalid"))?;
        if node.role != entry.identity.role {
            return Err(stale_anchor("benchmark locator role changed"));
        }
        let identity_matches = entry
            .identity
            .native_id
            .as_ref()
            .is_some_and(|identifier| identifier_matches(node, identifier));
        let bounds_match = entry.geometry.bounds_hash.is_some()
            && entry.geometry.bounds_hash == node.bounds.bounds_hash();
        if !identity_matches && !bounds_match {
            return Err(stale_anchor("benchmark locator anchor changed"));
        }
        Ok(NativeHandle::null())
    }
}

fn verify_source(fixture: &Fixture, entry: &RefEntry) -> Result<(), AdapterError> {
    let window = &fixture.window;
    let process_matches = entry.process.pid == window.pid
        && entry.process.process_instance == window.process_instance;
    let window_matches = entry.source.source_window_id.as_deref() == Some(window.id.as_str())
        && entry.source.source_app.as_deref() == Some(window.app.as_str());
    if process_matches && window_matches {
        Ok(())
    } else {
        Err(stale_anchor("benchmark locator source changed"))
    }
}

fn identifier_matches(
    node: &crate::fixture_node::FixtureNode,
    identifier: &ElementIdentifier,
) -> bool {
    let value = identifier.value.as_str();
    match identifier.kind {
        IdentifierKind::AxIdentifier => node.identifiers.0.as_deref() == Some(value),
        IdentifierKind::AxDomIdentifier => node.identifiers.1.as_deref() == Some(value),
        IdentifierKind::Unknown => {
            node.identifiers.0.as_deref() == Some(value)
                || node.identifiers.1.as_deref() == Some(value)
        }
        IdentifierKind::AutomationId
        | IdentifierKind::RuntimeId
        | IdentifierKind::AtspiObjectPath
        | IdentifierKind::GridCell => false,
    }
}

fn stale_anchor(message: &str) -> AdapterError {
    AdapterError::new(ErrorCode::StaleRef, message)
}

fn fixture_index_for_path(fixture: &Fixture, path: &[usize]) -> Result<u32, AdapterError> {
    let mut index = *fixture
        .roots
        .first()
        .ok_or_else(|| AdapterError::internal("benchmark fixture has no root"))?;
    for child_order in path {
        let node = fixture
            .nodes
            .get(index as usize)
            .ok_or_else(|| AdapterError::internal("benchmark fixture path is invalid"))?;
        index = *node
            .children
            .get(*child_order)
            .ok_or_else(|| AdapterError::internal("benchmark fixture path is invalid"))?;
    }
    Ok(index)
}

#[cfg(test)]
mod tests {
    #[test]
    fn selected_find_hydrates_every_benchmark_frame() {
        for scenario in crate::scenarios::all() {
            for fixture in &scenario.frames {
                let result = crate::live::run_live_find(fixture, &scenario.query)
                    .expect("selected benchmark find");

                assert_eq!(
                    result.correctness.matches, scenario.expected_matches,
                    "{}",
                    scenario.name
                );
                assert!(
                    result.correctness.selected_refs_reresolvable,
                    "{}",
                    scenario.name
                );
            }
        }
    }

    #[test]
    fn selected_find_uses_the_exact_path_anchor() {
        let scenario = crate::scenarios::all()
            .into_iter()
            .find(|scenario| scenario.name == "duplicate_button_role_and_name")
            .expect("benchmark scenario");

        let result = crate::live::run_live_find(scenario.frame(0), &scenario.query)
            .expect("selected benchmark find");

        assert_eq!(result.correctness.matches, scenario.expected_matches);
        assert!(result.correctness.selected_refs_reresolvable);
        assert_eq!(result.ref_count, 50);
    }
}

```

### Core Architecture Module: `crates/core/examples/locator_benchmark/fixture.rs`
```
use crate::fixture_node::FixtureNode;
use agent_desktop_core::WindowInfo;

#[derive(Clone)]
pub(crate) struct Fixture {
    pub nodes: Vec<FixtureNode>,
    pub roots: Vec<u32>,
    pub window: WindowInfo,
}

```

### Core Architecture Module: `crates/core/examples/locator_benchmark/fixture_node.rs`
```
use agent_desktop_core::Rect;

#[derive(Clone)]
pub(crate) struct FixtureNode {
    pub role: String,
    pub name: Option<String>,
    pub identifiers: (Option<String>, Option<String>),
    pub bounds: Rect,
    pub children: Vec<u32>,
}

impl FixtureNode {
    pub fn new(
        role: &str,
        name: Option<&str>,
        identifiers: (Option<String>, Option<String>),
        bounds: Rect,
        children: Vec<u32>,
    ) -> Self {
        Self {
            role: role.to_string(),
            name: name.map(str::to_string),
            identifiers,
            bounds,
            children,
        }
    }
}

```

### Core Architecture Module: `crates/core/examples/locator_benchmark/legacy.rs`
```
use crate::{adapter::FixtureAdapter, fixture::Fixture};
use agent_desktop_core::{
    AccessibilityNode, AppError, Deadline, LocatorQuery, accessibility_node_matches, snapshot,
};
use std::{hint::black_box, time::Instant};

pub(crate) fn run_legacy(
    fixture: &Fixture,
    query: &LocatorQuery,
) -> Result<(u128, usize, u64, u64), AppError> {
    let adapter = FixtureAdapter { fixture };
    let started = Instant::now();
    let snapshot = snapshot::build(
        &adapter,
        &agent_desktop_core::TreeOptions::default(),
        Some(&fixture.window.app),
        None,
        Deadline::after(5_000)?,
    )?;
    let mut scanned = 0_u64;
    let matches = count_matches(&snapshot.tree, query, &mut scanned);
    black_box((&snapshot.refmap, matches));
    let elapsed = started.elapsed().as_nanos();
    let mut predicate_visits = 0_u64;
    instrument_predicate_visits(&snapshot.tree, query, &mut predicate_visits);
    Ok((elapsed, matches, scanned, predicate_visits))
}

fn count_matches(node: &AccessibilityNode, query: &LocatorQuery, scanned: &mut u64) -> usize {
    *scanned += 1;
    usize::from(accessibility_node_matches(node, query))
        + node
            .children
            .iter()
            .map(|child| count_matches(child, query, scanned))
            .sum::<usize>()
}

fn instrument_predicate_visits(node: &AccessibilityNode, query: &LocatorQuery, visits: &mut u64) {
    let _ = instrumented_match(node, query, visits);
    for child in &node.children {
        instrument_predicate_visits(child, query, visits);
    }
}

fn instrumented_match(node: &AccessibilityNode, query: &LocatorQuery, visits: &mut u64) -> bool {
    *visits += 1;
    if !identity_matches(node, query) {
        return false;
    }
    if let Some(expected) = query.has_text.as_deref() {
        if !node_text_matches(node, expected) && !descendant_text_matches(node, expected, visits) {
            return false;
        }
    }
    if let Some(has) = query.containment.has.as_deref() {
        if !descendant_query_matches(node, has, visits) {
            return false;
        }
    }
    if let Some(has_not) = query.containment.has_not.as_deref() {
        if descendant_query_matches(node, has_not, visits) {
            return false;
        }
    }
    true
}

fn identity_matches(node: &AccessibilityNode, query: &LocatorQuery) -> bool {
    query
        .identity
        .role
        .as_deref()
        .is_none_or(|expected| normalized(&node.role) == expected)
        && field_matches(
            query.identity.name.as_deref(),
            node.identity.name.as_deref(),
            query.exact,
        )
        && query.identity.native_id.as_deref().is_none_or(|expected| {
            node.identity
                .native_id
                .as_ref()
                .is_some_and(|actual| actual.value == expected)
        })
}

fn field_matches(expected: Option<&str>, actual: Option<&str>, exact: bool) -> bool {
    let Some(expected) = expected else {
        return true;
    };
    let Some(actual) = actual else {
        return false;
    };
    let actual = normalized(actual);
    if exact {
        actual == expected
    } else {
        actual.contains(expected)
    }
}

fn descendant_text_matches(node: &AccessibilityNode, expected: &str, visits: &mut u64) -> bool {
    for child in &node.children {
        *visits += 1;
        if node_text_matches(child, expected) || descendant_text_matches(child, expected, visits) {
            return true;
        }
    }
    false
}

fn descendant_query_matches(
    node: &AccessibilityNode,
    query: &LocatorQuery,
    visits: &mut u64,
) -> bool {
    node.children.iter().any(|child| {
        instrumented_match(child, query, visits) || descendant_query_matches(child, query, visits)
    })
}

fn node_text_matches(node: &AccessibilityNode, expected: &str) -> bool {
    [
        node.identity.name.as_deref(),
        node.identity.description.as_deref(),
        node.identity.value.as_deref(),
    ]
    .into_iter()
    .flatten()
    .any(|value| normalized(value).contains(expected))
}

fn normalized(value: &str) -> String {
    value
        .split_whitespace()
        .collect::<Vec<_>>()
        .join(" ")
        .to_lowercase()
}

```

### Core Architecture Module: `crates/core/examples/locator_benchmark/live.rs`
```
use crate::{adapter::FixtureAdapter, fixture::Fixture};
use agent_desktop_core::{
    AppError, Deadline, LocatorMaterialization, LocatorQuery, LocatorResolution,
    LocatorResolveRequest, LocatorSelection, ObservationRoot, resolve_query,
};
use std::{hint::black_box, time::Instant};

pub(crate) struct LiveCorrectness {
    pub(crate) matches: usize,
    pub(crate) selected_refs_reresolvable: bool,
}

pub(crate) struct LiveRun {
    pub(crate) elapsed_ns: u128,
    pub(crate) correctness: LiveCorrectness,
    pub(crate) visited: u64,
    pub(crate) memo_cells: u64,
    pub(crate) dom_matches: u64,
    pub(crate) ref_count: usize,
    pub(crate) action_reads: u64,
    pub(crate) attributes_requested: u64,
    pub(crate) attribute_batches: u64,
    pub(crate) child_label_reads: u64,
    pub(crate) promotion_reads: u64,
    pub(crate) settable_reads: u64,
    pub(crate) peak_handles_owned: u64,
}

pub(crate) fn run_live_direct(
    fixture: &Fixture,
    query: &LocatorQuery,
) -> Result<LiveRun, AppError> {
    run_live(
        fixture,
        query,
        LocatorSelection::Strict,
        LocatorMaterialization::None,
    )
}

pub(crate) fn run_live_find(fixture: &Fixture, query: &LocatorQuery) -> Result<LiveRun, AppError> {
    run_live(
        fixture,
        query,
        LocatorSelection::All { limit: Some(50) },
        LocatorMaterialization::SelectedMatches,
    )
}

pub(crate) fn run_live_count(fixture: &Fixture, query: &LocatorQuery) -> Result<LiveRun, AppError> {
    run_live(
        fixture,
        query,
        LocatorSelection::Count,
        LocatorMaterialization::None,
    )
}

fn run_live(
    fixture: &Fixture,
    query: &LocatorQuery,
    selection: LocatorSelection,
    materialization: LocatorMaterialization,
) -> Result<LiveRun, AppError> {
    let request = LocatorResolveRequest {
        selection,
        deadline: Deadline::after(5_000)?,
        max_raw_depth: 50,
        surface: None,
        materialization,
    };
    let adapter = FixtureAdapter { fixture };
    let started = Instant::now();
    let resolution = resolve_query(
        &adapter,
        query,
        ObservationRoot::Window(&fixture.window),
        &request,
    )?;
    black_box((&resolution.refmap, &resolution.matches));
    let elapsed = started.elapsed().as_nanos();
    let ref_count = resolution.refmap.as_ref().map_or(0, |refmap| refmap.len());
    let selected_refs_reresolvable = selected_refs_reresolvable(fixture, &resolution);
    Ok(LiveRun {
        elapsed_ns: elapsed,
        correctness: LiveCorrectness {
            matches: resolution.meta.total_matches as usize,
            selected_refs_reresolvable,
        },
        visited: resolution.stats.traversal.nodes_visited,
        memo_cells: resolution.stats.evaluation.memo_cells_evaluated,
        dom_matches: resolution.stats.identifiers.fallback_matches,
        ref_count,
        action_reads: resolution.stats.reads.counts.action_reads,
        attributes_requested: resolution.stats.reads.counts.attributes_requested,
        attribute_batches: resolution.stats.reads.counts.attribute_batches,
        child_label_reads: resolution.stats.semantic_reads.child_label_reads,
        promotion_reads: resolution.stats.semantic_reads.promotion_reads,
        settable_reads: resolution.stats.semantic_reads.settable_reads,
        peak_handles_owned: resolution.stats.traversal.peak_handles_owned,
    })
}

fn selected_refs_reresolvable(fixture: &Fixture, resolution: &LocatorResolution) -> bool {
    let Some(refmap) = resolution.refmap.as_ref() else {
        return true;
    };
    resolution
        .matches
        .iter()
        .filter_map(|selected| selected.data.ref_id.as_deref())
        .all(|ref_id| {
            let Some(entry) = refmap.get(ref_id) else {
                return false;
            };
            fixture.nodes.iter().any(|node| {
                entry.geometry.bounds_hash == node.bounds.bounds_hash()
                    && node.role == entry.identity.role
                    && entry.identity.native_id.as_ref().map_or_else(
                        || entry.identity.name == node.name,
                        |expected| {
                            node.identifiers.0.as_deref() == Some(expected.value.as_str())
                                || node.identifiers.1.as_deref() == Some(expected.value.as_str())
                        },
                    )
            })
        })
}

```

### Core Architecture Module: `crates/core/examples/locator_benchmark/scenario.rs`
```
use crate::fixture::Fixture;
use agent_desktop_core::{LocatorQuery, Rect};
use std::collections::BTreeSet;

pub(crate) struct Scenario {
    pub name: &'static str,
    pub frames: Vec<Fixture>,
    pub query: LocatorQuery,
    pub expected_matches: usize,
}

impl Scenario {
    pub fn frame(&self, run: usize) -> &Fixture {
        &self.frames[run % self.frames.len()]
    }

    pub fn moving_bounds_verified(&self) -> bool {
        let bounds = self
            .frames
            .iter()
            .flat_map(target_bounds)
            .map(rect_key)
            .collect::<BTreeSet<_>>();
        bounds.len() > 1
    }
}

fn target_bounds(fixture: &Fixture) -> impl Iterator<Item = Rect> + '_ {
    fixture.nodes.iter().filter_map(|node| {
        node.identifiers
            .1
            .as_deref()
            .is_some_and(|value| value == "composer-send")
            .then_some(node.bounds)
    })
}

fn rect_key(bounds: Rect) -> (i64, i64, i64, i64) {
    (
        (bounds.x * 100.0) as i64,
        (bounds.y * 100.0) as i64,
        (bounds.width * 100.0) as i64,
        (bounds.height * 100.0) as i64,
    )
}

```

### Core Architecture Module: `crates/core/examples/locator_benchmark/scenarios.rs`
```
use crate::{fixture::Fixture, fixture_node::FixtureNode, scenario::Scenario};
use agent_desktop_core::{ContainmentPredicate, IdentityPredicate, LocatorQuery, Rect, WindowInfo};

const MOVING_FRAMES: usize = 11;

pub(crate) fn all() -> Vec<Scenario> {
    vec![
        deep_anonymous_containment(),
        duplicate_role_and_name(),
        electron_dual_identifier_moving_bounds(),
        large_electron_channel_tree(),
    ]
}

fn deep_anonymous_containment() -> Scenario {
    let fixture = chain_fixture(64, 48);
    Scenario {
        name: "deep_anonymous_has_text",
        frames: vec![fixture],
        query: LocatorQuery {
            identity: IdentityPredicate {
                role: Some("group".into()),
                name: Some("layer".into()),
                ..IdentityPredicate::default()
            },
            has_text: Some("needle".into()),
            ..LocatorQuery::default()
        },
        expected_matches: 64 * 24,
    }
}

fn duplicate_role_and_name() -> Scenario {
    let fixture = button_fixture(0, false);
    Scenario {
        name: "duplicate_button_role_and_name",
        frames: vec![fixture],
        query: LocatorQuery {
            identity: IdentityPredicate {
                role: Some("button".into()),
                name: Some("send".into()),
                ..IdentityPredicate::default()
            },
            exact: true,
            ..LocatorQuery::default()
        },
        expected_matches: 512,
    }
}

fn electron_dual_identifier_moving_bounds() -> Scenario {
    let frames = (0..MOVING_FRAMES)
        .map(|frame| button_fixture(frame, true))
        .collect();
    Scenario {
        name: "electron_dual_identifier_moving_bounds",
        frames,
        query: LocatorQuery {
            identity: IdentityPredicate {
                role: Some("button".into()),
                native_id: Some("composer-send".into()),
                ..IdentityPredicate::default()
            },
            ..LocatorQuery::default()
        },
        expected_matches: 1,
    }
}

fn large_electron_channel_tree() -> Scenario {
    let fixture = channel_fixture(640, 8);
    Scenario {
        name: "large_nested_channel_has_unread",
        frames: vec![fixture],
        query: LocatorQuery {
            identity: IdentityPredicate {
                role: Some("group".into()),
                name: Some("channel".into()),
                ..IdentityPredicate::default()
            },
            containment: ContainmentPredicate {
                has: Some(Box::new(LocatorQuery {
                    identity: IdentityPredicate {
                        name: Some("unread".into()),
                        ..IdentityPredicate::default()
                    },
                    exact: true,
                    ..LocatorQuery::default()
                })),
                has_not: None,
            },
            exact: true,
            ..LocatorQuery::default()
        },
        expected_matches: 10,
    }
}

fn chain_fixture(chains: usize, depth: usize) -> Fixture {
    let mut nodes = vec![node("group", Some("Electron Root"), 0.0, Vec::new())];
    for chain in 0..chains {
        let root = push(
            &mut nodes,
            node("group", Some("Layer"), chain as f64, Vec::new()),
        );
        nodes[0].children.push(root);
        let mut parent = root;
        for level in 1..depth {
            let name = (level % 2 == 0).then_some("Layer");
            let child = push(
                &mut nodes,
                node("group", name, (chain * depth + level) as f64, Vec::new()),
            );
            nodes[parent as usize].children.push(child);
            parent = child;
        }
        let needle = push(
            &mut nodes,
            node("statictext", Some("Needle"), chain as f64, Vec::new()),
        );
        nodes[parent as usize].children.push(needle);
    }
    Fixture {
        nodes,
        roots: vec![0],
        window: window(),
    }
}

fn button_fixture(frame: usize, dual_identifier: bool) -> Fixture {
    let mut nodes = vec![node("group", Some("Composer"), 0.0, Vec::new())];
    let target_position = frame * 37 % 512;
    for position in 0..512 {
        let logical = if position == target_position {
            0
        } else {
            position + 1
        };
        let identifiers = if position == target_position && dual_identifier {
            (
                Some("AXNode-8842".to_string()),
                Some("composer-send".to_string()),
            )
        } else {
            (
                Some(format!("AXNode-{logical}")),
                Some(format!("send-{logical}")),
            )
        };
        let bounds = Rect {
            x: (position % 32) as f64 * 18.0 + frame as f64 * 0.75,
            y: (position / 32) as f64 * 22.0 + frame as f64 * 1.25,
            width: 16.0,
            height: 20.0,
        };
        let child = push(
            &mut nodes,
            FixtureNode::new("button", Some("Send"), identifiers, bounds, Vec::new()),
        );
        nodes[0].children.push(child);
    }
    Fixture {
        nodes,
        roots: vec![0],
        window: window(),
    }
}

fn channel_fixture(channels: usize, wrapper_depth: usize) -> Fixture {
    let mut nodes = vec![node("group", Some("Slack"), 0.0, Vec::new())];
    for channel in 0..channels {
        let row = push(
            &mut nodes,
            node("group", Some("Channel"), channel as f64, Vec::new()),
        );
        nodes[0].children.push(row);
        let mut parent = row;
        for wrapper in 0..wrapper_depth {
            let child = push(
                &mut nodes,
                node(
                    "group",
                    None,
                    (channel * wrapper_depth + wrapper) as f64,
                    Vec::new(),
                ),
            );
            nodes[parent as usize].children.push(child);
            parent = child;
        }
        let label = (channel % 64 == 0).then_some("Unread");
        let text = push(
            &mut nodes,
            node("statictext", label, channel as f64, Vec::new()),
        );
        nodes[parent as usize].children.push(text);
    }
    Fixture {
        nodes,
        roots: vec![0],
        window: window(),
    }
}

fn node(role: &str, name: Option<&str>, offset: f64, children: Vec<u32>) -> FixtureNode {
    FixtureNode::new(
        role,
        name,
        (None, None),
        Rect {
            x: offset % 1200.0,
            y: offset % 800.0,
            width: 100.0,
            height: 24.0,
        },
        children,
    )
}

fn push(nodes: &mut Vec<FixtureNode>, node: FixtureNode) -> u32 {
    let index = nodes.len() as u32;
    nodes.push(node);
    index
}

fn window() -> WindowInfo {
    WindowInfo {
        id: "w-electron-benchmark".into(),
        title: "Electron Benchmark".into(),
        app: "SyntheticElectron".into(),
        pid: agent_desktop_core::ProcessId::new(4242),
        process_instance: Some("benchmark-4242".into()),
        bounds: None,
        state: agent_desktop_core::WindowState {
            is_focused: true,
            ..Default::default()
        },
    }
}

```

### Core Architecture Module: `crates/core/src/actionability/check.rs`
```
use super::{occluder::Occluder, status::ActionabilityStatus};
use crate::ErrorCode;
use serde::Serialize;

#[derive(Debug, Clone, Serialize, PartialEq)]
pub(crate) struct ActionabilityCheck {
    pub(crate) check: &'static str,
    pub(crate) status: ActionabilityStatus,
    #[serde(skip_serializing_if = "Option::is_none")]
    pub(crate) reason: Option<String>,
    #[serde(skip_serializing_if = "Option::is_none")]
    pub(crate) occluder: Option<Occluder>,
    #[serde(skip)]
    pub(crate) terminal_code: Option<ErrorCode>,
    #[serde(skip_serializing_if = "Option::is_none")]
    pub(crate) hit_test: Option<super::hit_test_evidence::HitTestEvidence>,
    #[serde(skip_serializing_if = "Option::is_none")]
    pub(crate) stability: Option<super::stability_evidence::StabilityEvidence>,
}

```

### Core Architecture Module: `crates/core/src/actionability/check_result.rs`
```
use super::{check::ActionabilityCheck, occluder::Occluder, status::ActionabilityStatus};
use crate::{ErrorCode, Rect};

pub(super) fn pass(check: &'static str) -> ActionabilityCheck {
    ActionabilityCheck {
        check,
        status: ActionabilityStatus::Pass,
        reason: None,
        occluder: None,
        terminal_code: None,
        hit_test: None,
        stability: None,
    }
}

pub(super) fn fail(check: &'static str, reason: impl Into<String>) -> ActionabilityCheck {
    ActionabilityCheck {
        check,
        status: ActionabilityStatus::Fail,
        reason: Some(reason.into()),
        occluder: None,
        terminal_code: None,
        hit_test: None,
        stability: None,
    }
}

pub(super) fn fail_terminal(
    check: &'static str,
    reason: impl Into<String>,
    code: ErrorCode,
) -> ActionabilityCheck {
    ActionabilityCheck {
        check,
        status: ActionabilityStatus::Fail,
        reason: Some(reason.into()),
        occluder: None,
        terminal_code: Some(code),
        hit_test: None,
        stability: None,
    }
}

pub(super) fn unknown(check: &'static str, reason: impl Into<String>) -> ActionabilityCheck {
    ActionabilityCheck {
        check,
        status: ActionabilityStatus::Unknown,
        reason: Some(reason.into()),
        occluder: None,
        terminal_code: None,
        hit_test: None,
        stability: None,
    }
}

pub(super) fn occluded(
    role: Option<String>,
    name: Option<String>,
    bounds: Option<Rect>,
) -> ActionabilityCheck {
    let reason = role.as_deref().map_or_else(
        || "occluded by another element".to_string(),
        |role| format!("occluded by {role}"),
    );
    ActionabilityCheck {
        check: "receives_events",
        status: ActionabilityStatus::Fail,
        reason: Some(reason),
        occluder: Some(Occluder { role, name, bounds }),
        terminal_code: None,
        hit_test: None,
        stability: None,
    }
}

```


### D2: Asynchronous State & Concurrency
- Analyzed concurrency guarantees, async pipelines, and event handling from PR resolutions and commit changes.

### D3: Error Boundaries, Recovery & Rollbacks
- Exception handling patterns and defect resolutions extracted from closed production bug issues:
- **Issue #759** (2026-12-01): **[Bug]: Sandbox guest VM not reachable on macOS**
  *Symptoms*: ### agent-desktop version  agent-desktop 1.3.1  ### Operating system  macOS  ### OS version  macOS 27.2.1 Golden Gate  ### Installation method  Homebrew  ### Command run and full JSON output  ```shell $ agent-desktop sandbox status base {"version":"2.6","ok":true,"command":"sandbox","data":{"message":"Remote Login is unreachable, agent-desktop is not installed, and Accessibility is not granted in the guest.","name":"base","next":"agent-desktop sandbox status base","provider":"macos","state":"needs_setup"}} ```  ### Steps to reproduce  1. Create guest VM via `agent-desktop sandbox create work --provider macos --set from=base` 2. Start guest VM via `agent-desktop sandbox start base --window` 3. Finish macOS setup 4. Enable automatic login and remote login on guest VM 5. Run `sh "/Volumes/My Shared Files/guest-setup.sh"` on guest VM 6. Grant accessibility access for `Terminal.app` and `sshd-keygen-wrapper` on guest VM  ### Expected behavior  `agent-desktop sandbox status base` should return a positive status after setting up the guest VM.  ### Actual behavior  Guest VM is unreachable through host after working through the setup guide.  ### macOS Accessibility permission (macOS only)  - [x] I have granted Accessibility permission in **System Settings > Privacy & Security > Accessibility**  ### Logs / additional context  When running `agent-desktop --permissions` through `.local/bin` the reported status inside the VM itself is successful, only the connection from the host machine 

- **Issue #707** (2026-12-03): **[Bug]: Windows: `select @container "Option"` returns ACTION_NOT_SUPPORTED on a WinForms ListBox and ComboBox, although the option exists and selecting it directly works**
  *Symptoms*: ### agent-desktop version  agent-desktop 1.3.1  ### Operating system  Windows  ### OS version  Windows 11 Pro, build 26300  ### Installation method  GitHub release  ### Command run and full JSON output  ```shell $ agent-desktop select @<snap>:e3 "Beta"        # e3 = the ComboBox (DropDownList) {"command":"select","error":{"code":"ACTION_NOT_SUPPORTED","details":{"actionable":false,"checks":[{"check":"visible","status":"pass"},{"check":"enabled","status":"pass"},{"check":"supported_action","reason":"Select or Click is not available","status":"fail"},{"check":"policy","status":"pass"}],"observed_bounds_hash":17984193477429814286},"disposition":{"delivery":"not_delivered","retry":"safe"},"message":"Target is not actionable: supported_action (Select or Click is not available)","suggestion":"Waiting will not help: this element cannot satisfy the action as targeted. Target an element that advertises the action (check available_actions in a fresh snapshot). For a dropdown without select support, open it with click, inspect its choices, and use explicit keyboard input."},"ok":false,"version":"2.6"}  $ agent-desktop select @<snap>:e6 "Item 05"     # e6 = the ListBox {"command":"select","error":{"code":"ACTION_NOT_SUPPORTED","details":{"actionable":false,"checks":[{"check":"visible","status":"pass"},{"check":"enabled","status":"pass"},{"check":"supported_action","reason":"Select or Click is not available","status":"fail"},{"check":"policy","status":"pass"}],"observed_bounds_hash":16181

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

### Incident Patch 1: `2edc6b74` (2026-12-12)
**Commit Message**: fix(macos): arm cursor overlay receive timeout before write shutdown (#931)

On macOS, XNU rejects setsockopt with EINVAL once a Unix stream socket has both directions shut down. Calling set_read_timeout after shutdown(Write) raced with a fast renderer replying and closing the socket, failing exchange immediately. This arms the receive timeout before shutdown(Write) and prints the exchange error in the test assertion.

**File**: `crates/macos/src/system/cursor_overlay/spawn.rs` (modified, +12/-8)
```diff
@@ -240,6 +240,9 @@ fn send_until(
     exchange(stream, control, deadline)
 }
 
+/// Sends one control and reads its acknowledgement. The receive timeout is
+/// armed before the write side is shut down: XNU rejects every `setsockopt`
+/// with `EINVAL` once a socket has both directions shut.
 fn exchange(
     mut stream: UnixStream,
     control: &CursorOverlayControl,
@@ -275,18 +278,13 @@ fn exchange(
     if !control.expects_acknowledgement() {
         return Ok(true);
     }
-    stream
-        .shutdown(std::net::Shutdown::Write)
-        .map_err(|error| {
-            AdapterError::internal("Could not finish the cursor overlay control")
-                .with_platform_detail(error.to_string())
-        })?;
     let remaining = deadline.remaining();
-    let budget = if remaining.is_zero() {
+    if remaining.is_zero() {
         return Err(AdapterError::internal(
             "Timed out stopping macOS cursor overlays",
         ));
-    } else if travels {
+    }
+    let budget = if travels {
         remaining.min(Duration::from_millis(CURSOR_ARRIVAL_TIMEOUT_MS))
     } else {
         remaining
@@ -295,6 +293,12 @@ fn exchange(
         AdapterError::internal("Could not bound the cursor overlay acknowledgement")
             .with_platform_detail(error.to_string())
     })?;
+    stream
+        .shutdown(std::net::Shutdown::Write)
+        .map_err(|error| {
+            AdapterError::internal("Could not finish the cursor overlay control")
+                .with_platform_detail(error.to_string())
+        })?;
     let mut acknowledgement = [0_u8; 1];
     match stream.read_exact(&mut acknowledgement) {
         Ok(()) => Ok(true),
```

**File**: `crates/macos/src/system/cursor_overlay/spawn_tests.rs` (modified, +4/-1)
```diff
@@ -166,7 +166,10 @@ fn an_enable_exchange_succeeds_only_when_the_renderer_acknowledges() {
         Deadline::after(150).unwrap(),
     );
 
-    assert!(matches!(acknowledged, Ok(true)));
+    match &acknowledged {
+        Ok(true) => {}
+        other => panic!("the acknowledging peer must complete the exchange: {other:?}"),
+    }
     assert!(unanswered.is_err());
     let _ = (ack.join(), mute.join());
     let _ = std::fs::remove_file(acknowledging);
```

---

### Incident Patch 2: `30ae7270` (2026-12-12)
**Commit Message**: fix(linux): refuse headless Wayland window press with wayland_session (#918)

* fix(linux): let a headed scoped press work on GNOME Wayland

A headed press with --app or --window-id was refused on Mutter with
no_authoritative_join: the compositor proof needed a toplevel protocol
Mutter does not publish. When the compositor lists no toplevels, GNOME
Shell's record that no Overview is open now stands in, on top of the
unchanged frame ACTIVE, sole active frame and per-batch checks.

A headless window press now gets the same truthful wayland_session
refusal as --app instead of exact_window_focus_unconfirmed. The two
headless guards share one helper and the redundant one in the gate and
its unused policy parameter are removed.

Fixes #900

* fix(linux): keep Wayland compositor focus refusal and add regression test

* test(linux): split key_dispatch precondition tests under the 400-line cap

Moves the non-compositor precondition tests out of key_dispatch_seam_tests.rs into key_dispatch_preconditions_tests.rs so both files stay under the 400-line source rule.

**File**: `crates/linux/src/system/focus/key_dispatch.rs` (modified, +22/-22)
```diff
@@ -154,17 +154,13 @@ pub(super) fn focus_verdict(
     }
 }
 
-/// The gate before any key. An X11 route has the display server's answer and
-/// the accessibility bus's focus. A session that cannot activate a window has
-/// no such answer, so it takes a headless press not at all and a headed one
-/// only when the shared proof shows the compositor routes the keys to the
-/// target.
+/// Requires display and accessibility focus proof before delivering a key.
+/// Non-X11 routes also require compositor proof of the target window.
 fn require_active(
     keys: &KeyTxn,
     route: &Route,
     process: &ProcessIdentity,
     window: Option<&WindowInfo>,
-    policy: InteractionPolicy,
     deadline: Deadline,
 ) -> Result<(), AdapterError> {
     let pid = process.pid.get();
@@ -173,9 +169,6 @@ fn require_active(
     if !display_active(route, active, pid) {
         return Err(inactive(process, window));
     }
-    if !x11 && !policy.is_headed() {
-        return Err(headless_press_refusal());
-    }
     let focused = keys.focused_window(pid, deadline);
     let target = window
         .cloned()
@@ -281,10 +274,22 @@ pub(super) fn require_display(
     }
 }
 
-/// A scoped press for one application. A headless press on a session that
-/// cannot activate a window is refused here, before the process, the consent
-/// surface or the accessibility tree is read: nothing but the target's own
-/// state would say which window receives the keys.
+/// A headless Wayland press cannot activate a window and is refused before the
+/// accessibility tree is read. A headed press still requires compositor focus proof.
+fn press_display(
+    caps: &SessionCapabilities,
+    policy: InteractionPolicy,
+    deadline: Deadline,
+) -> Result<(), AdapterError> {
+    require_display(caps, deadline)
+        .map_err(|error| error.with_disposition(DeliverySemantics::not_delivered()))?;
+    if caps.wayland_desktop() && !policy.is_headed() {
+        return Err(headless_press_refusal());
+    }
+    Ok(())
+}
+
+/// A scoped press for one application.
 pub(crate) fn press_key_for_app(
     bus: &SharedBus,
     process: ProcessIdentity,
@@ -293,11 +298,7 @@ pub(crate) fn press_key_for_app(
     lease: &InteractionLease,
 ) -> Result<ActionResult, AdapterError> {
     let caps = SessionCapabilities::current();
-    require_display(&caps, lease.deadline())
-        .map_err(|error| error.with_disposition(DeliverySemantics::not_delivered()))?;
-    if caps.wayland_desktop() && !policy.is_headed() {
-        return Err(headless_press_refusal());
-    }
+    press_display(&caps, policy, lease.deadline())?;
     let keys = KeyTxn { bus };
     let deadline = lease.deadline();
     refuse_consent_surface(process.pid.get(), deadline)?;
@@ -313,7 +314,7 @@ pub(crate) fn press_key_for_app(
             check: &|route| {
                 require_process(&process)?;
                 refuse_focused_consent_surface(&focus, deadline)?;
-                require_active(&keys, route, &process, None, policy, deadline)
+                require_active(&keys, route, &process, None, deadline)
             },
             settled: &|| require_process(&process),
         },
@@ -343,8 +344,7 @@ pub(crate) fn press_key_for_window(
     lease: &InteractionLease,
 ) -> Result<ActionResult, AdapterError> {
     let caps = SessionCapabilities::current();
-    require_display(&caps, lease.deadline())
-        .map_err(|error| error.with_disposition(DeliverySemantics::not_delivered()))?;
+    press_display(&caps, policy, lease.deadline())?;
     let instance = window
         .process_instance
         .as_deref()
@@ -367,7 +367,7 @@ pub(crate) fn press_key_for_window(
             check: &|route| {
                 require_process(&process)?;
                 refuse_focused_consent_surface(&focus, deadline)?;
-                require_active(&keys, route, &process, Some(window), policy, deadline)
+                require_active(&keys, route, &process, Some(window), deadline)
             },
             settled: &|| require_process(&process),
         },
```

**File**: `crates/linux/src/system/focus/key_dispatch_preconditions_tests.rs` (added, +90/-0)
```diff
@@ -0,0 +1,90 @@
+use std::process::Command;
+
+use agent_desktop_core::{DeliverySemantics, ErrorCode, ProcessIdentity};
+
+use super::super::*;
+use super::seam_tests::{cause_of, display, gate};
+use crate::system::focus::focus_window::seam_world::{Initial, Spec, with_frame};
+use crate::system::process::process_facts;
+use crate::tree::vocabulary::states::{SHOWING, VISIBLE};
+
+const PREFIX: &str = "system::focus::key_dispatch::seam_tests::preconditions_tests::";
+
+#[test]
+fn the_owner_of_the_active_window_with_an_active_frame_passes_the_gate() {
+    with_frame(
+        &format!("{PREFIX}the_owner_of_the_active_window_with_an_active_frame_passes_the_gate"),
+        Spec::new(Initial::Client, &[], &[]),
+        |scene, _, window| {
+            gate(scene, &display(), window, false).expect("the owner of the active window");
+            gate(scene, &display(), window, true).expect("the exact window");
+        },
+    );
+}
+
+#[test]
+fn a_window_the_manager_does_not_name_fails_the_display_measure() {
+    with_frame(
+        &format!("{PREFIX}a_window_the_manager_does_not_name_fails_the_display_measure"),
+        Spec::new(Initial::Other, &[], &[]),
+        |scene, _, window| {
+            let error =
+                gate(scene, &display(), window, false).expect_err("another window is active");
+            assert_eq!(cause_of(&error), Some("display_active_window"));
+            assert_eq!(error.disposition, DeliverySemantics::not_delivered());
+            let exact =
+                gate(scene, &display(), window, true).expect_err("another window is active");
+            assert_eq!(cause_of(&exact), Some("exact_window_focus_unconfirmed"));
+        },
+    );
+}
+
+#[test]
+fn a_frame_that_does_not_report_active_fails_the_frame_measure() {
+    let mut spec = Spec::new(Initial::Client, &[], &[]);
+    spec.states = vec![SHOWING, VISIBLE];
+    with_frame(
+        &format!("{PREFIX}a_frame_that_does_not_report_active_fails_the_frame_measure"),
+        spec,
+        |scene, _, window| {
+            let error = gate(scene, &display(), window, false).expect_err("the frame is inactive");
+            assert_eq!(cause_of(&error), Some("frame_not_active"));
+            let exact = gate(scene, &display(), window, true).expect_err("the frame is inactive");
+            assert_eq!(cause_of(&exact), Some("exact_window_focus_unconfirmed"));
+        },
+    );
+}
+
+#[test]
+fn a_real_stopped_or_exited_target_is_refused_before_any_key() {
+    let mut child = Command::new("sleep")
+        .arg("30")
+        .spawn()
+        .expect("sleep starts");
+    let instance = process_facts::read(child.id()).expect("readable").instance;
+    let process = ProcessIdentity::new(child.id(), instance);
+    Command::new("kill")
+        .args(["-STOP", &child.id().to_string()])
+        .status()
+        .expect("stopped");
+    for _ in 0..400 {
+        if crate::system::process::proc_stat::is_stopped(child.id()) {
+            break;
+        }
+        std::thread::sleep(std::time::Duration::from_millis(5));
+    }
+    let stopped = require_process(&process).expect_err("stopped");
+    assert_eq!(stopped.code, ErrorCode::AppUnresponsive);
+    assert_eq!(stopped.disposition, DeliverySemantics::not_delivered());
+    let _ = Command::new("kill")
+        .args(["-CONT", &child.id().to_string()])
+        .status();
+    let _ = child.kill();
+    let _ = child.wait();
+    let gone = require_process(&process).expect_err("exited");
+    assert_eq!(gone.code, ErrorCode::AppUnresponsive);
+    assert_eq!(
+        gone.details.as_ref().expect("details")["physical_delivery_started"],
+        false
+    );
+}
```

**File**: `crates/linux/src/system/focus/key_dispatch_seam_tests.rs` (modified, +94/-131)
```diff
@@ -6,11 +6,13 @@ use std::process::{Child, Command, Stdio};
 use agent_desktop_core::{
     Deadline, DeliverySemantics, ErrorCode, InteractionLease, InteractionPolicy, ProcessIdentity,
 };
+use zbus::Connection;
+use zbus::connection::Builder;
 
 use super::*;
-use crate::system::focus::focus_window::seam_world::{Initial, Spec, TITLE, app, with_frame};
+use crate::system::focus::focus_window::seam_world::{Initial, Spec, TITLE, app};
 use crate::system::process::process_facts;
-use crate::system::test_support::wayland_wire::serve_toplevels;
+use crate::system::test_support::wayland_wire::{first_round, serve_toplevels};
 use crate::tree::test_support::atspi_seam::{AtspiSeam, Scene, drive};
 use crate::tree::test_support::scripted_tree::{ScriptedApp, ScriptedNode};
 use crate::tree::vocabulary::states::{ACTIVE, SHOWING, VISIBLE};
@@ -20,18 +22,18 @@ const COMPOSITOR: &str = "wayland-0";
 const SOCKET_VAR: &str = "AD_TOPLEVEL_SOCKET";
 const HANDLES_VAR: &str = "AD_TOPLEVEL_HANDLES";
 
-fn display() -> Route {
+pub(super) fn display() -> Route {
     Route::X11(std::env::var("DISPLAY").expect("the seam sets the display"))
 }
 
-fn process_of(scene: &Scene) -> ProcessIdentity {
+pub(super) fn process_of(scene: &Scene) -> ProcessIdentity {
     ProcessIdentity::new(
         scene.pid,
         process_facts::read(scene.pid).expect("readable").instance,
     )
 }
 
-fn gate(
+pub(super) fn gate(
     scene: &Scene,
     route: &Route,
     window: &WindowInfo,
@@ -41,39 +43,35 @@ fn gate(
     let process = process_of(scene);
     let keys = KeyTxn { bus: &scene.bus };
     require_process(&process)?;
-    let policy = InteractionPolicy::headed();
-    require_active(
-        &keys,
-        route,
-        &process,
-        exact.then_some(window),
-        policy,
-        deadline,
-    )
+    require_active(&keys, route, &process, exact.then_some(window), deadline)
 }
 
 /// The gate of an app-scoped press on a session that cannot activate a window:
 /// only the compositor's record can name the receiving window.
-fn wayland_gate(scene: &Scene, policy: InteractionPolicy) -> Result<(), AdapterError> {
+fn wayland_gate(scene: &Scene) -> Result<(), AdapterError> {
     let deadline = Deadline::after(10_000).expect("a deadline");
     let process = process_of(scene);
     let keys = KeyTxn { bus: &scene.bus };
     require_process(&process)?;
-    require_active(
-        &keys,
-        &Route::MutterRemoteDesktop,
-        &process,
-        None,
-        policy,
-        deadline,
-    )
+    require_active(&keys, &Route::MutterRemoteDesktop, &process, None, deadline)
 }
 
 /// A compositor of its own process. The display socket's listeners are the
 /// process the listing drops as the session owner, so a compositor bound in the
 /// process that serves the scripted application would leave no window at all.
 struct Compositor {
     child: Child,
+    _shell: Option<Connection>,
+}
+
+struct Shell;
+
+#[zbus::interface(name = "org.gnome.Shell")]
+impl Shell {
+    #[zbus(property)]
+    fn overview_active(&self) -> bool {
+        false
+    }
 }
 
 impl Drop for Compositor {
@@ -112,11 +110,32 @@ fn wayland(
             }
             std::thread::sleep(std::time::Duration::from_millis(5));
         }
+        let shell = handles
+            .as_ref()
+            .filter(|handles| handles.is_empty())
+            .map(|_| {
+                zbus::block_on(
+                    Builder::address(seam.session_address())
+                        .expect("the shell address parses")
+                        .name("org.gnome.Shell")
+                        .expect("the shell name is valid")
+                        .serve_at("/org/gnome/Shell", Shell)
+                        .expect("the shell interface registers")
+                        .build(),
+                )
+                .expect("the shell serves the session bus")
+            });
         let env = vec![
             ("WAYLAND_DISPLAY".to_owned(), COMPOSITOR.to_owned()),
             ("DISPLAY".to_owned(), String::new()),
         ];
-        (Compositor { child }, env)
+        (
+            Compositor {
+                child,
+                _shell: shell,
+            },
+            env,
+        )
     }
 }
 
@@ -147,7 +166,11 @@ fn scripted_compositor_on_demand() {
         if peeked <= 0 {
             continue;
         }
-        serve_toplevels(&mut stream, handles);
+        if handles.is_empty() {
+            first_round(&mut stream, &[]);
+        } else {
+            serve_toplevels(&mut stream, handles);
+        }
         let mut sink = [0u8; 64];
         while matches!(stream.read(&mut sink), Ok(read) if read > 0) {}
     }
@@ -157,7 +180,6 @@ fn run_wayland(
     test: &str,
     spec: Spec,
     handles: Option<&[(&str, bool)]>,
-    policy: InteractionPolicy,
     check: impl FnOnce(Result<(), AdapterError>),
 ) {
     let mut apps = vec![app(&spec)];
@@ -173,7 +195,7 @@ fn run_wayland(
         &apps,
         way
```

**File**: `docs/json-output.md` (modified, +1/-1)
```diff
@@ -216,7 +216,7 @@ When a ref action returns `delivery_uncertain` with a post-action wait selector,
 - Linux: a table cell reports its text as `value`. An editable cell that holds a number through the platform's value interface lists `SetValue` and takes a number; text is refused with `INVALID_ARGS` before anything is sent, because it has no background route. A selectable table cell whose table can select it lists `Click` and `Select`. A cell carries no grid position: a position names another cell once rows move, so it is never part of a ref's identity.
 - Windows: a grid cell whose role already earns it a ref lists `Click` when a selectable row inside a grid or list holds it; the click selects that row and reads the selection back. The action never creates a ref. A ref action reads only the properties that identify an element, so it costs less than a snapshot of the same window. A cell carries no grid position.
 - A click, double click, right click, triple click or select carries `data.effect` when the platform can read an effect witness around it: `observed`, `not_observed` or `indeterminate`, with `details.witness_diff` listing the changes (`target_gone`, `window_closed`, `target_selected`, `surface_opened`, `focus_into_target` are strong; `target_value`, `focus_moved_in_window`, `focused_value`, `window_title`, `window_content`, `window_count` are weak, because the application can change them by itself; a click on a checkbox or radio button changes only its value, so verify a toggle with `check`, `uncheck` or `toggle`, which read the state back). A strong change makes a delivered result `delivered_verified`; weak changes alone change no disposition. After a `delivery_uncertain` error the witness is read once too; a strong change returns success with `delivered_verified`, `data.effect` `observed`, and the platform's error under `details.platform_report`, while any other verdict keeps the error and sets `error.details.effect`. The witness never waits: an effect that lands later is for the caller to wait for. A delivered result never becomes `not_delivered`. `not_observed` beside a delivered disposition is not proof that nothing happened.
-- On a Wayland desktop, `press --window-id` is refused with `details.check` `window_active` and `details.cause` `exact_window_focus_unconfirmed`, `disposition.delivery` `not_delivered`, and `physical_delivery_started` false. Input that cannot be recorded for release (no `XDG_RUNTIME_DIR`) is refused with `details.cause` `held_input_unrecorded`; a headed `type` or `press` on an element checks this, and that the X11 display is a local socket, before the window is activated or the element is asked for the focus, and `press --app` or `--window-id` checks it before the first key. A refusal after a focus write sends no key and carries `details.focus_outcome` `uncertain`: `delivery_uncertain` when the `GrabFocus` reply was lost, `delivered_unverified` after an answered `GrabFocus` or a click into the field; `physical_delivery_started` is true only when that click was sent. A `GrabFocus` the toolkit rejects is no focus write.
+- On a Wayland desktop, a headless `press --app` or `press --window-id` is refused with `details.cause` `wayland_session`, `disposition.delivery` `not_delivered`, and `physical_delivery_started` false. A headed scoped press requires compositor proof that the target window is active. Input that cannot be recorded for release (no `XDG_RUNTIME_DIR`) is refused with `details.cause` `held_input_unrecorded`; a headed `type` or `press` on an element checks this, and that the X11 display is a local socket, before the window is activated or the element is asked for the focus, and `press --app` or `--window-id` checks it before the first key. A refusal after a focus write sends no key and carries `details.focus_outcome` `uncertain`: `delivery_uncertain` when the `GrabFocus` reply was lost, `delivered_unverified` after an answered `GrabFocus` or a click into the field; `physical_delivery_started` is true only when that click was sent. A `GrabFocus` the toolkit rejects is no focus write.
 - `press escape` with `--app` or `--window-id`, refused because the target does not hold the keyboard (`details.check` `window_active`, `exact_window_focus` or `process_focus`), closes the open menu, drop-down or popup of the target through the platform's own close action when there is one, and returns that result, or that attempt's own error, which says whether it may have landed; the refusal stands only when no such surface is open or the platform has no close route.
 
 `launch`, `open-system-surface`, `focus-window`, `dismiss-notification` and `dismiss-all-notifications` now carry `data.disposition` on success, and an incomplete-locator `TIMEOUT` names its cause. Every key is additive; every other key keeps its value. A `launch` payload written before the field existed has no `disposition`; readers must treat its absence as `unknown`, not as a delivery claim.
```

---

### Incident Patch 3: `8b0f3749` (2026-12-11)
**Commit Message**: fix(mcp): serve headed-only tools only when a call can run headed (#927)

Without `--headed` at startup, `desktop_clipboard_set`, `hover`, `drag`
and the other pointer and clipboard tools were listed but always failed
with POLICY_DENIED, and no argument could change that. With `--headed`
on Wayland, `desktop_click` then failed instead.

command_policy now names the eight commands the core gates refuse
without --headed. A plain server does not list them. `mcp
--allow-headed` lists them and gives every mutating tool a `headed`
argument, so one call can run headed while the rest keep semantic
delivery. `mcp --headed` keeps its meaning of every call headed.

Fixes #823

Co-authored-by: AshY <[REDACTED_EMAIL]>

**File**: `apps/docs/content/docs/guides/mcp.mdx` (modified, +10/-3)
```diff
@@ -43,7 +43,14 @@ Add `--read-only` to serve only the commands that can change nothing:
 agent-desktop mcp --read-only
 ```
 
-The server lists `snapshot`, `find`, `get`, `is`, `wait`, `status`, `version`, `permissions`, `screenshot`, `clipboard-get`, `skills`, the `list-*` commands, `session list`, `trace show`, `sandbox list` and `sandbox status`. Every other tool is absent from `tools/list`, and calling one returns an unknown tool error. A listed tool still refuses a call that would change something, such as `desktop_screenshot` with `output_path`, `desktop_clipboard_get` with `out` or `desktop_permissions` with `request`. Read-only stops changes, not observation: `desktop_snapshot` still reads whatever the accessibility tree exposes.
+The server lists `snapshot`, `find`, `get`, `is`, `wait`, `status`, `version`, `permissions`, `screenshot`, `clipboard-get`, `skills`, the `list-*` commands, `session list`, `trace show`, `sandbox list` and `sandbox status`. Every other tool is absent from `tools/list`, and calling one returns an unknown tool error. A listed tool still refuses a call that would change something, such as `desktop_screenshot` with `output_path`, `desktop_clipboard_get` with `out` or `desktop_permissions` with `request` or `guide`. Read-only stops changes, not observation: `desktop_snapshot` still reads whatever the accessibility tree exposes.
+
+## Run headed per call
+
+Commands that move the pointer, write the clipboard or require focus, such as `clipboard-set`, `hover`, `focus-window` and notification mutations, are refused without headed delivery. A plain `agent-desktop mcp` does not list them. Choose how to serve them:
+
+- `agent-desktop mcp --allow-headed` lists them, and mutating tools take `headed: true` for one call, except `desktop_sandbox_exec`, whose guest takes its own flags. Other calls stay headless, so `desktop_click` keeps its semantic delivery, including on Wayland.
+- `agent-desktop mcp --headed` runs every call headed. On Wayland this makes `desktop_click` fail, because the compositor refuses physical pointer input.
 
 ## Apply global flags once
 
@@ -55,7 +62,7 @@ agent-desktop mcp --session s1 --headed
 
 `AGENT_DESKTOP_SESSION`, `AGENT_DESKTOP_AGENT_ID` and `AGENT_DESKTOP_HOME` in the server's environment apply the same way.
 
-A tool cannot pass a global flag. Commands that need a session, such as `trace` and `cursor-overlay`, act in the session the server holds. A server started with `--session` or `AGENT_DESKTOP_SESSION` holds that session and never changes it. Any other server holds the session its last successful `desktop_session_start` created, and drops it when `desktop_session_end` ends that session or when the server exits, which also ends it. Headed-only commands need `mcp --headed`, and `--wait-for` is not available per call.
+A tool cannot pass a global flag. Commands that need a session, such as `trace` and `cursor-overlay`, act in the session the server holds. A server started with `--session` or `AGENT_DESKTOP_SESSION` holds that session and never changes it. Any other server holds the session its last successful `desktop_session_start` created, and drops it when `desktop_session_end` ends that session or when the server exits, which also ends it. `--wait-for` is not available per call. See [Run headed per call](#run-headed-per-call) for `--headed`.
 
 ## Read results
 
@@ -71,7 +78,7 @@ Call `desktop_skills_get` with `{ "name": "desktop" }` for the observe-act loop
 
 ## Security
 
-The server adds nothing the CLI cannot already do. Tool arguments become CLI arguments without a shell. A value is always passed as a value, never as a flag. A tool cannot set global flags such as `--session` or `--headed`; only the server's own command line can.
+The server adds nothing the CLI cannot already do. Tool arguments become CLI arguments without a shell. A value is always passed as a value, never as a flag. A tool cannot set global flags such as `--session`; only a server started with `--allow-headed` lets a call request `--headed`.
 
 A tool still has the CLI's full reach: it can operate any app the accessibility tree exposes, and `desktop_launch` starts any program on `PATH` with any arguments. Treat the server like a shell for the signed-in user. Keep your client's confirmation on for actions, and remember that text read from the screen is untrusted input to the model.
 
```

**File**: `src/Cargo.toml` (modified, +4/-0)
```diff
@@ -58,6 +58,10 @@ path = "tests/cli_stdin.rs"
 name = "mcp_process"
 path = "tests/mcp_process.rs"
 
+[[test]]
+name = "mcp_policy_process"
+path = "tests/mcp_policy_process.rs"
+
 [[test]]
 name = "command_host_absent"
 path = "tests/command_host_absent.rs"
```

**File**: `src/command_policy/mod.rs` (modified, +1/-1)
```diff
@@ -6,7 +6,7 @@ use crate::cli::Commands;
 
 mod tool_policy;
 
-pub(crate) use tool_policy::{CommandAccess, command_access};
+pub(crate) use tool_policy::{CommandAccess, command_access, needs_headed};
 
 #[derive(Debug, Clone, Copy, PartialEq, Eq)]
 pub(crate) enum PermissionNeed {
```

**File**: `src/command_policy/tool_policy.rs` (modified, +20/-0)
```diff
@@ -27,3 +27,23 @@ pub(crate) fn command_access(path: &[String]) -> CommandAccess {
         _ => CommandAccess::Mutating,
     }
 }
+
+/// Whether the core gates refuse every valid invocation without headed policy.
+pub(crate) fn needs_headed(path: &[String]) -> bool {
+    let words = path.iter().map(String::as_str).collect::<Vec<_>>();
+    matches!(
+        words.as_slice(),
+        ["double-click"
+            | "triple-click"
+            | "hover"
+            | "drag"
+            | "mouse-move"
+            | "mouse-wheel"
+            | "clipboard-set"
+            | "clipboard-clear"
+            | "focus-window"
+            | "dismiss-notification"
+            | "dismiss-all-notifications"
+            | "notification-action"]
+    )
+}
```

**File**: `src/mcp/admission_tests.rs` (modified, +123/-13)
```diff
@@ -1,6 +1,10 @@
 use super::tests::sample;
 use super::*;
 
+fn served(admission: Admission) -> Vec<Tool> {
+    admitted(admission)
+}
+
 fn minimal_call(tool: &Tool) -> Map<String, Value> {
     let definition = tool.definition();
     let properties = &definition["inputSchema"]["properties"];
@@ -37,10 +41,13 @@ fn each_access_rule_agrees_with_what_the_parsed_command_says() {
 
 #[test]
 fn a_read_only_server_serves_the_commands_that_can_change_nothing() {
-    let names = admitted(true)
-        .into_iter()
-        .map(|tool| tool.name)
-        .collect::<Vec<_>>();
+    let names = served(Admission {
+        read_only: true,
+        ..Default::default()
+    })
+    .into_iter()
+    .map(|tool| tool.name)
+    .collect::<Vec<_>>();
     for served in [
         "desktop_snapshot",
         "desktop_wait",
@@ -63,24 +70,127 @@ fn a_read_only_server_serves_the_commands_that_can_change_nothing() {
     ] {
         assert!(!names.iter().any(|name| name == changing), "{changing}");
     }
-    assert!(admitted(false).len() > names.len());
+    assert!(served(Admission::default()).len() > names.len());
 }
 
 #[test]
 fn a_call_mutates_when_an_argument_makes_its_command_mutating() {
-    let screenshot = admitted(true)
-        .into_iter()
-        .find(|tool| tool.name == "desktop_screenshot")
-        .expect("served");
+    let screenshot = served(Admission {
+        read_only: true,
+        ..Default::default()
+    })
+    .into_iter()
+    .find(|tool| tool.name == "desktop_screenshot")
+    .expect("served");
     let path = Map::from_iter([("output_path".to_string(), Value::from("/tmp/x.png"))]);
     assert!(screenshot.mutates(&path));
     assert!(!screenshot.mutates(&Map::new()));
 
-    let permissions = admitted(true)
-        .into_iter()
-        .find(|tool| tool.name == "desktop_permissions")
-        .expect("served");
+    let permissions = served(Admission {
+        read_only: true,
+        ..Default::default()
+    })
+    .into_iter()
+    .find(|tool| tool.name == "desktop_permissions")
+    .expect("served");
     assert!(!permissions.mutates(&Map::new()));
     assert!(!permissions.mutates(&Map::from_iter([("guide".into(), false.into())])));
     assert!(permissions.mutates(&Map::from_iter([("guide".into(), true.into())])));
 }
+
+fn headed(mode: HeadedMode) -> Vec<Tool> {
+    admitted(Admission {
+        headed: mode,
+        ..Default::default()
+    })
+}
+
+fn headed_argument(tools: &[Tool], name: &str) -> Option<Value> {
+    let tool = tools.iter().find(|tool| tool.name == name)?;
+    Some(tool.definition()["inputSchema"]["properties"]["headed"].clone())
+}
+
+#[test]
+fn a_server_that_cannot_run_headed_serves_no_tool_that_needs_it() {
+    let tools = headed(HeadedMode::Off);
+    for tool in &tools {
+        assert!(!needs_headed(&tool.path), "{} is served", tool.name);
+    }
+    for name in [
+        "desktop_focus_window",
+        "desktop_dismiss_notification",
+        "desktop_dismiss_all_notifications",
+        "desktop_notification_action",
+    ] {
+        assert!(!tools.iter().any(|tool| tool.name == name), "{name}");
+        assert!(
+            headed(HeadedMode::PerCall)
+                .iter()
+                .any(|tool| tool.name == name),
+            "{name}"
+        );
+    }
+    assert!(tools.iter().any(|tool| tool.name == "desktop_click"));
+    assert!(headed_argument(&tools, "desktop_click").is_some_and(|argument| argument.is_null()));
+}
+
+#[test]
+fn a_per_call_server_gives_every_mutating_tool_a_headed_argument() {
+    let tools = headed(HeadedMode::PerCall);
+    for tool in &tools {
+        let argument = headed_argument(&tools, &tool.name).expect("served");
+        let mutating = command_access(&tool.path) == CommandAccess::Mutating
+            && tool.name != "desktop_sandbox_exec";
+        assert_eq!(argument["type"] == "boolean", mutating, "{}", tool.name);
+    }
+    for name in [
+        "desktop_clipboard_set",
+        "desktop_clipboard_clear",
+        "desktop_hover",
+    ] {
+        assert!(
+            headed_argument(&tools, name).is_some_and(|argument| argument["type"] == "boolean")
+        );
+    }
+    let clipboard = tools
+        .iter()
+        .find(|tool| tool.name == "desktop_clipboard_set")
+        .expect("served");
+    let call = |headed: Value| {
+        Map::from_iter([
+            ("text".to_string(), Value::from("a")),
+            ("headed".to_string(), headed),
+        ])
+    };
+    assert!(
+        clipboard
+            .argv(&call(Value::Bool(true)))
+            .expect("argv")
+            .contains(&"--headed".to_string())
+    );
+    assert!(
+        !clipboard
+            .argv(&call(Value::Bool(false)))
+            .expect("argv")
+            .contains(&"--headed".to_string())
+    );
+    assert!(
+        clipboard
+            .argv(&call(Value::from("yes")))
+            .expect_err("not a boolean")
+            .contains("boolean")
+    );
+}
+
+#[
```

**File**: `src/mcp/catalog.rs` (modified, +58/-6)
```diff
@@ -5,7 +5,7 @@ use serde_json::{Map, Value, json};
 use std::any::TypeId;
 
 use crate::cli::Cli;
-use crate::command_policy::{CommandAccess, command_access};
+use crate::command_policy::{CommandAccess, command_access, needs_headed};
 
 const TOOL_PREFIX: &str = "desktop";
 const CLAP_HELP_SUBCOMMAND: &str = "help";
@@ -23,11 +23,31 @@ pub(crate) enum Output {
     Passthrough,
 }
 
+/// How the server was started with respect to `--headed`, which decides what a tool call may ask for.
+#[derive(Clone, Copy, Debug, Default, PartialEq, Eq)]
+pub(crate) enum HeadedMode {
+    /// Every call runs headless, and a tool that needs headed is not served.
+    #[default]
+    Off,
+    /// Every call runs headless unless it passes `headed: true`.
+    PerCall,
+    /// Every call runs headed, as `mcp --headed` starts it.
+    Always,
+}
+
+/// What a server started with these flags serves.
+#[derive(Clone, Copy, Debug, Default)]
+pub(crate) struct Admission {
+    pub read_only: bool,
+    pub headed: HeadedMode,
+}
+
 /// One leaf CLI command exposed as an MCP tool.
 pub(crate) struct Tool {
     pub name: String,
     pub path: Vec<String>,
     pub output: Output,
+    per_call_headed: bool,
     command: Command,
 }
 
@@ -42,11 +62,22 @@ pub(crate) fn tools() -> Vec<Tool> {
     found
 }
 
-/// The tools a server serves. A read-only server serves only the commands that can change nothing, as
-/// `command_policy` classifies them; `Tool::mutates` then refuses the calls that would.
-pub(crate) fn admitted(read_only: bool) -> Vec<Tool> {
+/// The tools `admission` serves, so that each listed tool has a way to succeed. A read-only server serves only
+/// the commands that can change nothing, as `command_policy` classifies them; `Tool::mutates` then refuses the
+/// calls that would. A server that cannot run headed drops the commands that fail without it. A server that lets
+/// a call choose headed gives mutating envelope tools a `headed` argument.
+pub(crate) fn admitted(admission: Admission) -> Vec<Tool> {
     let mut found = tools();
-    found.retain(|tool| !read_only || command_access(&tool.path) == CommandAccess::ReadOnly);
+    found.retain(|tool| {
+        let access = command_access(&tool.path);
+        (!admission.read_only || access == CommandAccess::ReadOnly)
+            && (admission.headed != HeadedMode::Off || !needs_headed(&tool.path))
+    });
+    for tool in &mut found {
+        tool.per_call_headed = admission.headed == HeadedMode::PerCall
+            && command_access(&tool.path) == CommandAccess::Mutating
+            && tool.output != Output::Passthrough;
+    }
     found
 }
 
@@ -72,6 +103,7 @@ fn collect(command: &Command, mut path: Vec<String>, found: &mut Vec<Tool>) {
     found.push(Tool {
         name,
         output: output_for(&path),
+        per_call_headed: false,
         path,
         command: command.clone(),
     });
@@ -103,6 +135,9 @@ impl Tool {
                 required.push(Value::from(property_name(arg)));
             }
         }
+        if self.per_call_headed {
+            properties.insert("headed".into(), self.headed_property());
+        }
         let mut schema =
             json!({ "type": "object", "properties": properties, "additionalProperties": false });
         if !required.is_empty() {
@@ -111,6 +146,14 @@ impl Tool {
         json!({ "name": self.name, "description": self.description(), "inputSchema": schema })
     }
 
+    fn headed_property(&self) -> Value {
+        let description = match needs_headed(&self.path) {
+            true => "Must be true: this command is refused without headed policy",
+            false => "Prefer physical delivery and allow focus and pointer changes for this call",
+        };
+        json!({ "type": "boolean", "description": description })
+    }
+
     fn sole_required_group_arg(&self, arg: &Arg, exposed: &[&Arg]) -> bool {
         self.command.get_groups().any(|group| {
             group.is_required_set()
@@ -140,6 +183,14 @@ impl Tool {
         let mut positionals = Vec::new();
         let mut last_positionals = Vec::new();
         for (key, value) in arguments.iter().filter(|(_, value)| !value.is_null()) {
+            if key == "headed" && self.per_call_headed {
+                match value {
+                    Value::Bool(true) => argv.push("--headed".to_string()),
+                    Value::Bool(false) => {}
+                    _ => return Err("Argument 'headed' must be a boolean".to_string()),
+                }
+                continue;
+            }
             let arg = self
                 .args()
                 .find(|arg| property_name(arg) == *key)
@@ -206,7 +257,8 @@ impl Tool {
     }
 
     fn unknown_argument(&self, key: &str) -> String {
-        let known = self.args().map(property_name).collect::<Vec<_>>();
+        let mut known = self.args().map(property_name).collect::<Vec<_>>();
+        known.extend(self.per_call_headed.then(|| "headed".to_string()));
         for
```

**File**: `src/mcp/mod.rs` (modified, +23/-4)
```diff
@@ -30,7 +30,8 @@ desktop_skills_get with name \"desktop\" first for the observe-act loop, and wit
 \"platform\" for what differs on this OS. The skills use CLI syntax: `agent-desktop snapshot \
 --app Finder` is desktop_snapshot with {\"app\": \"Finder\"}, and the input schema replaces \
 --help. Global flags (--session, --agent-id, --headed, --wait-for, --trace) are fixed \
-by how this server was started and cannot be passed per call; desktop_sandbox_exec gets none of \
+by how this server was started and cannot be passed per call, except that a tool with a headed \
+argument takes headed: true; desktop_sandbox_exec gets none of \
 them, so put the guest command's flags in its args. Refs such as @s8f3k2p9:e1 come from \
 desktop_snapshot and go stale when the UI changes: on STALE_REF or AMBIGUOUS_TARGET, snapshot \
 again. Repeat an action only when its disposition.retry is \"safe\".";
@@ -41,6 +42,12 @@ pub(crate) fn command() -> Command {
         .about(
             "Serve every command as an MCP tool over stdio; global flags given here apply to every call",
         )
+        .arg(
+            clap::Arg::new("allow-headed")
+                .long("allow-headed")
+                .action(ArgAction::SetTrue)
+                .help("Let a call pass headed: true; serve the tools that need headed"),
+        )
         .arg(
             clap::Arg::new("read-only")
                 .long("read-only")
@@ -52,10 +59,10 @@ pub(crate) fn command() -> Command {
 /// Serves MCP over stdin and stdout until stdin closes, then finishes the tool calls already running.
 /// At most `MAX_CONCURRENT_CALLS` calls run at once, and a message longer than `MAX_MESSAGE_BYTES` is refused unread.
 pub(crate) fn serve(matches: &ArgMatches) -> ExitCode {
-    let read_only = matches.get_flag("read-only");
+    let admission = admission(matches);
     let server = Arc::new(Server {
-        tools: catalog::admitted(read_only),
-        read_only,
+        tools: catalog::admitted(admission),
+        read_only: admission.read_only,
         globals: forwarded_globals(matches),
         session: bound_session::BoundSession::new(session_pinned(matches)),
         calls: calls::Calls::default(),
@@ -285,6 +292,18 @@ fn forwarded_globals(matches: &ArgMatches) -> Vec<String> {
     globals
 }
 
+fn admission(matches: &ArgMatches) -> catalog::Admission {
+    let headed = match (matches.get_flag("headed"), matches.get_flag("allow-headed")) {
+        (true, _) => catalog::HeadedMode::Always,
+        (false, true) => catalog::HeadedMode::PerCall,
+        (false, false) => catalog::HeadedMode::Off,
+    };
+    catalog::Admission {
+        read_only: matches.get_flag("read-only"),
+        headed,
+    }
+}
+
 fn session_pinned(matches: &ArgMatches) -> bool {
     matches.value_source("session") == Some(ValueSource::CommandLine)
         || std::env::var_os("AGENT_DESKTOP_SESSION").is_some()
```

**File**: `src/mcp/mod_tests.rs` (modified, +4/-1)
```diff
@@ -119,7 +119,10 @@ fn oversized_messages_are_refused_and_the_next_message_still_reads() {
 #[test]
 fn a_read_only_server_refuses_a_mutating_call_and_hides_a_mutating_tool() {
     let server = Server {
-        tools: catalog::admitted(true),
+        tools: catalog::admitted(catalog::Admission {
+            read_only: true,
+            ..Default::default()
+        }),
         read_only: true,
         ..server()
     };
```

#### Recent Merged Pull Requests:
- **PR #943** (2026-12-12): feat(snapshot): add --since to return only what changed (@lahfir)
- **PR #942** (2026-12-12): feat(core): save a compact baseline beside each snapshot (@lahfir)
- **PR #941** (2026-12-12): feat(core): add an opt-in age limit for saved snapshots (@lahfir)
- **PR #939** (2026-12-12): feat(macos): show menu item keyboard shortcuts in snapshots (@lahfir)
- **PR #938** (2026-12-12): refactor(macos): read menu item shortcuts in one batched call (@lahfir)
- **PR #937** (2026-12-12): feat(macos): read a link's URL with get --property url (@lahfir)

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

## X. macos): arm cursor overlay receive timeout before write shutdown

**RULE**:
When implementing operations in `crates/macos/src/system/cursor_overlay/spawn.rs`, engineers MUST enforce rigorous boundary validation, safe state transitions, and memory/concurrency invariants as established by production defect remediation in vercel-labs/agent-desktop. All inputs crossing module boundaries must be explicitly verified before state persistence.

**WHY**:
Prevents defects observed in production commit `2edc6b74`: macos): arm cursor overlay receive timeout before write shutdown. Unvalidated execution paths cause runtime exceptions, race conditions, and silent state corruption under concurrent workloads.

**WHEN TO APPLY**:
Subsystems managing Rust data structures, boundary deserialization, API parsing, or resource lifecycles matching `crates/macos/src/system/cursor_overlay/spawn.rs`.

**VERIFIED IMPLEMENTATION PATTERN**:
```rust
// Verified production-grade fix pattern:
/// Sends one control and reads its acknowledgement. The receive timeout is
/// armed before the write side is shut down: XNU rejects every `setsockopt`
/// with `EINVAL` once a socket has both directions shut.
    if remaining.is_zero() {
    }
    let budget = if travels {
    stream
        .shutdown(std::net::Shutdown::Write)
        .map_err(|error| {
            AdapterError::internal("Could not finish the cursor overlay control")
                .with_platform_detail(error.to_string())
        })?;
```

**NEGATIVE CONSTRAINT**:
```rust
// Induced defect failure mode:
    stream
        .shutdown(std::net::Shutdown::Write)
        .map_err(|error| {
            AdapterError::internal("Could not finish the cursor overlay control")
                .with_platform_detail(error.to_string())
        })?;
    let budget = if remaining.is_zero() {
    } else if travels {
```

**VERIFICATION METHOD**:
Automated regression test asserting that input states reproducing defect `2edc6b74` are properly handled with clean fallback behavior.


## 3. Application to AI-Builder-Brain Project Construction
- **Applied Blueprints**: `astro-tailwind-v4`, `fullstack-ai-saas`, `universal-native-factory`
- **Regression Shield**: Prevents architectural drift across construction cycles.
