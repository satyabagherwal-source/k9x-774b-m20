# Domain K — Quality & Verification Intelligence: Quality & Verification Intelligence: vercel-labs-agent-desktop-learnings Core Invariants

<!-- PROVENANCE_START
{
  "source_repository": "vercel-labs-agent-desktop-learnings",
  "source_url": "unknown",
  "source_version": "HEAD",
  "license": "Open-Source",
  "timestamp": "2026-12-16T02:55:11.096Z",
  "ai_provider": "universal-multi-artifact-distributor",
  "generator_version": "2.0.0-universal",
  "learning_id": "LEARN-EVO-vercel-labs-agent-desktop-learnings",
  "canonical_classification": "domain_intelligence"
}
PROVENANCE_END -->
> **Provenance**: Harvested from [vercel-labs-agent-desktop-learnings](unknown) (Revision: `HEAD`).  
> **License**: Open-Source | **Timestamp**: `2026-12-16T02:55:11.096Z`  
> **Learning ID**: `LEARN-EVO-vercel-labs-agent-desktop-learnings`


## 1. Domain Taxonomy & Context
- **Canonical Domain**: Domain K (Quality & Verification Intelligence)
- **Secondary Corroborating Domains**: G (Architecture Intelligence), D (Research & Knowledge Intelligence), A (Human & Need Intelligence), I (Content & Information Intelligence), H (Technical Construction Intelligence), M (Feedback & Evolution Intelligence), B (Product Intelligence), J (Search & Distribution Intelligence), L (Deployment & Operations Intelligence)
- **Confidence Rating**: 52%

## 2. Core Domain Invariants & Discovered Laws
The following architectural invariants have been empirically discovered and recorded from vercel-labs-agent-desktop-learnings:

> **Canonical Learning Artifact**: `07_PROJECT_LEARNING/vercel-labs-agent-desktop-learnings.md`  
> **Source**: github ([https://github.com/vercel-labs/agent-desktop](https://github.com/vercel-labs/agent-desktop))  
> **Source Version**: `6c6c965c`  
> **License**: Apache-2.0  
> **Synthesized By**: zero-clone-structural-synthesizer  
> **Timestamp**: 2026-12-16T02:54:22.899Z  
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
> **Harvest Timestamp**: 2026-12-16T02:54:22.715Z  
> **Compliance State**: Free Tier Guaranteed | Strict Rate-Limit Backoff Honored  

---

## 1. Context & Architectural Overview
- **Repository / Resource**: `vercel-labs/agent-desktop`
- **Description**: Computer use CLI for AI agents
- **Primary Language / Ecosystem**: Rust
- **Discovered Manifests / Configurations**: Cargo.toml, README.md
- **Stars / Engagement**: 29089 stars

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

### Incident Patch 1: `6c6c965c` (2026-12-16)
**Commit Message**: build: enable opt-level=3 on windows/linux crates and drop unused deps (#977)

The release profile already enabled opt-level=3 for core and macOS but
left Windows and Linux platform crates at opt-level=z. Platform manifests
also carried four unused dependencies (thiserror, base64, libc) and
tcp_listener carried an unused crate-level allow(dead_code).

Add opt-level=3 overrides for agent-desktop-windows and agent-desktop-linux,
remove the four unused dependencies, and drop the stale allow attribute.

**File**: `Cargo.lock` (modified, +0/-5)
```diff
@@ -58,7 +58,6 @@ dependencies = [
  "agent-desktop-linux",
  "agent-desktop-macos",
  "agent-desktop-windows",
- "libc",
  "serde_json",
  "smallvec",
  "tracing",
@@ -79,7 +78,6 @@ dependencies = [
  "reis",
  "rustix",
  "serde_json",
- "thiserror",
  "wayland-client",
  "wayland-protocols",
  "wayland-protocols-misc",
@@ -94,7 +92,6 @@ version = "1.4.1"
 dependencies = [
  "accessibility-sys",
  "agent-desktop-core",
- "base64",
  "core-foundation",
  "core-foundation-sys",
  "core-graphics",
@@ -104,7 +101,6 @@ dependencies = [
  "serde",
  "serde_json",
  "smallvec",
- "thiserror",
  "tracing",
 ]
 
@@ -115,7 +111,6 @@ dependencies = [
  "agent-desktop-core",
  "png",
  "serde_json",
- "thiserror",
  "tracing",
  "uiautomation",
  "windows",
```

**File**: `Cargo.toml` (modified, +6/-0)
```diff
@@ -55,6 +55,12 @@ opt-level = 3
 [profile.release.package.agent-desktop-macos]
 opt-level = 3
 
+[profile.release.package.agent-desktop-windows]
+opt-level = 3
+
+[profile.release.package.agent-desktop-linux]
+opt-level = 3
+
 [profile.ci]
 inherits      = "release"
 opt-level     = 1
```

**File**: `crates/ffi/Cargo.toml` (modified, +0/-1)
```diff
@@ -21,7 +21,6 @@ agent-desktop-core.workspace = true
 
 [target.'cfg(target_os = "macos")'.dependencies]
 agent-desktop-macos = { path = "../macos" }
-libc                = "0.2"
 
 [target.'cfg(target_os = "windows")'.dependencies]
 agent-desktop-windows = { path = "../windows" }
```

**File**: `crates/linux/Cargo.toml` (modified, +0/-1)
```diff
@@ -8,7 +8,6 @@ publish = false
 [dependencies]
 agent-desktop-core.workspace = true
 serde_json.workspace         = true
-thiserror.workspace          = true
 libc.workspace               = true
 async-io                     = "=2.6.0"
 futures-lite                 = "=2.6.1"
```

**File**: `crates/macos/Cargo.toml` (modified, +0/-4)
```diff
@@ -8,11 +8,9 @@ publish = false
 [dependencies]
 smallvec.workspace = true
 agent-desktop-core.workspace = true
-thiserror.workspace          = true
 serde.workspace              = true
 serde_json.workspace         = true
 tracing.workspace            = true
-base64.workspace             = true
 rustc-hash.workspace         = true
 libc.workspace               = true
 
@@ -35,7 +33,5 @@ path = "src/bin/agent-desktop-macos-helper.rs"
 name = "ax_probe"
 required-features = ["dev-tools"]
 
-[build-dependencies]
-
 [lints]
 workspace = true
```

**File**: `crates/macos/src/system/tcp_listener/mod.rs` (modified, +0/-2)
```diff
@@ -1,5 +1,3 @@
-#![allow(dead_code)]
-
 use agent_desktop_core::{AdapterError, Deadline, ProcessIdentity};
 use std::mem::size_of;
 
```

**File**: `crates/windows/Cargo.toml` (modified, +0/-1)
```diff
@@ -9,7 +9,6 @@ publish = false
 agent-desktop-core.workspace = true
 png                          = { version = "=0.18.1", default-features = false }
 serde_json.workspace         = true
-thiserror.workspace          = true
 tracing.workspace            = true
 
 [target.'cfg(target_os = "windows")'.dependencies]
```

---

### Incident Patch 2: `0b78fa8c` (2026-12-16)
**Commit Message**: test(core): add deterministic property tests for rect, trace_sanitize, and post_action (#976)

Rect geometry helpers, trace payload sanitization, and post-action
verification classification had example-based unit tests only.

Add zero-dependency deterministic property test suites covering geometric
invariants, redaction completeness, and post-action classification rules.

**File**: `crates/core/src/actions/post_action.rs` (modified, +6/-4)
```diff
@@ -386,13 +386,15 @@ fn verification_error(
 
 #[path = "post_action_replaced.rs"]
 mod replaced;
-#[path = "post_action_typing.rs"]
-mod typing;
-
 #[cfg(test)]
 #[path = "post_action_tests.rs"]
 mod tests;
-
 #[cfg(test)]
 #[path = "post_action_toggle_tests.rs"]
 mod toggle_tests;
+#[path = "post_action_typing.rs"]
+mod typing;
+
+#[cfg(test)]
+#[path = "post_action_property_tests.rs"]
+mod post_action_property_tests;
```

**File**: `crates/core/src/actions/post_action_property_tests.rs` (added, +323/-0)
```diff
@@ -0,0 +1,323 @@
+//! Disposition properties of action delivery over every combination of action
+//! kind, execution outcome, pre-witness and post-witness.
+
+use super::*;
+use crate::{ActionOps, Deadline, InputOps, ObservationOps, SystemOps};
+use std::sync::atomic::{AtomicUsize, Ordering};
+
+#[derive(Clone, Copy, Debug, PartialEq)]
+enum Kind {
+    SetValue,
+    Clear,
+    Expand,
+    Collapse,
+    TypeText,
+}
+
+#[derive(Clone, Copy, Debug, PartialEq)]
+enum Outcome {
+    Accepted,
+    Refused,
+    Uncertain,
+    ReportedUnsent,
+}
+
+#[derive(Clone, Copy, Debug, PartialEq)]
+enum Witness {
+    Matching,
+    Mismatching,
+    StaleRef,
+    Unreadable,
+}
+
+#[derive(Clone, Copy, Debug, PartialEq)]
+enum Pre {
+    Readable,
+    Unreadable,
+}
+
+const KINDS: [Kind; 5] = [
+    Kind::SetValue,
+    Kind::Clear,
+    Kind::Expand,
+    Kind::Collapse,
+    Kind::TypeText,
+];
+const OUTCOMES: [Outcome; 4] = [
+    Outcome::Accepted,
+    Outcome::Refused,
+    Outcome::Uncertain,
+    Outcome::ReportedUnsent,
+];
+const WITNESSES: [Witness; 4] = [
+    Witness::Matching,
+    Witness::Mismatching,
+    Witness::StaleRef,
+    Witness::Unreadable,
+];
+const PRES: [Pre; 2] = [Pre::Readable, Pre::Unreadable];
+
+struct Recorder {
+    kind: Kind,
+    outcome: Outcome,
+    pre: Pre,
+    post: Witness,
+    reads: AtomicUsize,
+    sends: AtomicUsize,
+}
+
+impl Recorder {
+    fn new(kind: Kind, outcome: Outcome, pre: Pre, post: Witness) -> Self {
+        Self {
+            kind,
+            outcome,
+            pre,
+            post,
+            reads: AtomicUsize::new(0),
+            sends: AtomicUsize::new(0),
+        }
+    }
+}
+
+impl ObservationOps for Recorder {
+    fn get_live_element(&self, _: &NativeHandle, _: Deadline) -> Result<LiveElement, AdapterError> {
+        self.reads.fetch_add(1, Ordering::SeqCst);
+        if self.sends.load(Ordering::SeqCst) == 0 {
+            return match self.pre {
+                Pre::Readable => Ok(element(Some(""), &[])),
+                Pre::Unreadable => Err(AdapterError::timeout("pre-read")),
+            };
+        }
+        match self.post {
+            Witness::Matching | Witness::Mismatching => Ok(self.post_element()),
+            Witness::StaleRef => Err(AdapterError::stale_ref("@e1")),
+            Witness::Unreadable => Err(AdapterError::timeout("post-read")),
+        }
+    }
+
+    fn get_text_selection(
+        &self,
+        _: &NativeHandle,
+        _: Deadline,
+    ) -> Result<Option<std::ops::Range<usize>>, AdapterError> {
+        Ok(None)
+    }
+}
+
+impl ActionOps for Recorder {
+    fn execute_action(
+        &self,
+        _: &NativeHandle,
+        _: ActionRequest,
+        _: &InteractionLease,
+    ) -> Result<ActionResult, AdapterError> {
+        self.sends.fetch_add(1, Ordering::SeqCst);
+        match self.outcome {
+            Outcome::Accepted => Ok(ActionResult::delivered_unverified("fake")),
+            Outcome::Refused => Err(AdapterError::new(
+                ErrorCode::ActionNotSupported,
+                "this element has no such affordance",
+            )),
+            Outcome::Uncertain => Err(AdapterError::timeout("native delivery")
+                .with_disposition(DeliverySemantics::uncertain())),
+            Outcome::ReportedUnsent => Err(AdapterError::timeout("refused before writing")
+                .with_disposition(DeliverySemantics::not_delivered())),
+        }
+    }
+}
+
+impl InputOps for Recorder {}
+impl SystemOps for Recorder {}
+
+impl Outcome {
+    fn wrote(self) -> bool {
+        matches!(self, Self::Accepted | Self::Uncertain)
+    }
+}
+
+fn element(value: Option<&str>, states: &[&str]) -> LiveElement {
+    LiveElement {
+        identity: crate::adapter::live_identity("field"),
+        state: crate::ElementState {
+            role: "textfield".into(),
+            states: states.iter().map(|state| state.to_string()).collect(),
+            value: value.map(str::to_string),
+            enabled: Some(true),
+            hidden: Some(false),
+            offscreen: Some(false),
+        },
+        states_complete: true,
+        bounds: None,
+        available_actions: vec![],
+    }
+}
+
+fn action(kind: Kind) -> Action {
+    match kind {
+        Kind::SetValue => Action::SetValue("alpha".into()),
+        Kind::Clear => Action::Clear,
+        Kind::Expand => Action::Expand,
+        Kind::Collapse => Action::Collapse,
+        Kind::TypeText => Action::TypeText("typed".into()),
+    }
+}
+
+fn verdict(result: &Result<ActionResult, AdapterError>) -> DeliverySemantics {
+    match result {
+        Ok(result) => result.disposition(),
+        Err(error) => error.disposition,
+    }
+}
+
+impl Recorder {
+    fn post_element(&self) -> LiveElement {
+        let matching = self.post == Witness::Matching;
+        let expanded: &[&str] = &["expanded"];
+        let none: &[&str] = &[];
+        match self.kind {
+            Kind::SetValue => ele
```

**File**: `crates/core/src/trace/trace_sanitize.rs` (modified, +4/-0)
```diff
@@ -129,3 +129,7 @@ fn redacted_value(value: Value) -> Value {
 #[cfg(test)]
 #[path = "trace_sanitize_tests.rs"]
 mod tests;
+
+#[cfg(test)]
+#[path = "trace_sanitize_property_tests.rs"]
+mod trace_sanitize_property_tests;
```

**File**: `crates/core/src/trace/trace_sanitize_property_tests.rs` (added, +333/-0)
```diff
@@ -0,0 +1,333 @@
+//! Properties of trace redaction over generated nested values: idempotence, no
+//! sensitive canary left anywhere, and untouched leaves kept at their path.
+
+use super::sanitize_trace_value;
+use serde_json::{Value, json};
+
+const TREES: usize = 400;
+
+/// Keys that name a secret in snake_case, camelCase, PascalCase and acronym runs.
+const SENSITIVE_KEYS: &[&str] = &[
+    "api_key",
+    "APIKey",
+    "apiKey",
+    "API_TOKEN",
+    "AuthSecret",
+    "passwordHash",
+    "PasswordHash",
+    "bearerToken",
+    "cookie",
+    "cookieHeader",
+    "authorization",
+    "Authorization",
+    "X-Api-Key",
+    "privateKey",
+    "credentials",
+    "jwt",
+    "passwd",
+    "secret",
+    "accessToken",
+    "Token",
+];
+
+/// Keys no redaction rule may touch.
+const SAFE_KEYS: &[&str] = &[
+    "alpha",
+    "beta",
+    "gamma",
+    "count",
+    "enabled",
+    "flags",
+    "nodes",
+    "region",
+    "index",
+    "kind",
+    "mode",
+    "level",
+    "phase",
+    "zoom",
+    "depth",
+    "width",
+    "height",
+    "color",
+    "shape",
+    "score",
+    "speed",
+    "rank",
+    "cursor",
+    "alpha_node",
+    "BetaGamma",
+];
+
+struct Rng(u64);
+
+impl Rng {
+    fn new(seed: u64) -> Self {
+        Self(seed | 1)
+    }
+
+    fn next_u64(&mut self) -> u64 {
+        let mut state = self.0;
+        state ^= state << 13;
+        state ^= state >> 7;
+        state ^= state << 17;
+        self.0 = state;
+        state
+    }
+
+    fn below(&mut self, bound: usize) -> usize {
+        (self.next_u64() % bound as u64) as usize
+    }
+
+    fn pick<'a>(&mut self, items: &'a [&'a str]) -> &'a str {
+        items[self.below(items.len())]
+    }
+}
+
+#[derive(Clone, PartialEq)]
+enum Segment {
+    Key(String),
+    Index(usize),
+}
+
+impl std::fmt::Debug for Segment {
+    fn fmt(&self, formatter: &mut std::fmt::Formatter<'_>) -> std::fmt::Result {
+        match self {
+            Self::Key(key) => write!(formatter, ".{key}"),
+            Self::Index(index) => write!(formatter, "[{index}]"),
+        }
+    }
+}
+
+struct Sample {
+    value: Value,
+    canaries: Vec<String>,
+    probes: Vec<(Vec<Segment>, String)>,
+    nulls: Vec<Vec<Segment>>,
+}
+
+struct Builder<'a> {
+    rng: &'a mut Rng,
+    sequence: usize,
+    canaries: Vec<String>,
+    probes: Vec<(Vec<Segment>, String)>,
+    nulls: Vec<Vec<Segment>>,
+}
+
+impl Builder<'_> {
+    fn canary(&mut self) -> String {
+        self.sequence += 1;
+        let canary = format!("CANARY{:04}{:016x}", self.sequence, self.rng.next_u64());
+        self.canaries.push(canary.clone());
+        canary
+    }
+
+    fn probe(&mut self, path: &[Segment]) -> Value {
+        self.sequence += 1;
+        let probe = format!("PROBE{:04}{:016x}", self.sequence, self.rng.next_u64());
+        self.probes.push((path.to_vec(), probe.clone()));
+        Value::String(probe)
+    }
+
+    fn sensitive(&mut self) -> Value {
+        let canary = self.canary();
+        match self.rng.below(4) {
+            0 => Value::String(canary),
+            1 => json!({ "leak": canary, "n": 1 }),
+            2 => json!([canary.clone(), { "deeper": canary }]),
+            _ => Value::Null,
+        }
+    }
+
+    fn value(&mut self, depth: usize, path: &mut Vec<Segment>) -> Value {
+        let choice = self.rng.below(if depth == 0 { 4 } else { 8 });
+        match choice {
+            0 | 6 => self.probe(path),
+            1 => Value::from(self.rng.below(10_000) as i64),
+            2 => Value::Bool(self.rng.below(2) == 0),
+            3 => Value::Null,
+            4 | 5 => self.object(depth, path),
+            _ => self.array(depth, path),
+        }
+    }
+
+    fn object(&mut self, depth: usize, path: &mut Vec<Segment>) -> Value {
+        let entries = 2 + self.rng.below(3);
+        let mut map = serde_json::Map::new();
+        for _ in 0..entries {
+            if self.rng.below(2) == 0 {
+                let key = self.rng.pick(SENSITIVE_KEYS).to_string();
+                if map.contains_key(&key) {
+                    continue;
+                }
+                let value = self.sensitive();
+                if value.is_null() {
+                    path.push(Segment::Key(key.clone()));
+                    self.nulls.push(path.clone());
+                    path.pop();
+                }
+                map.insert(key, value);
+                continue;
+            }
+            let key = self.rng.pick(SAFE_KEYS).to_string();
+            if map.contains_key(&key) {
+                continue;
+            }
+            path.push(Segment::Key(key.clone()));
+            let value = self.value(depth - 1, path);
+            path.pop();
+            map.insert(key, value);
+        }
+        Value::Object(map)
+    }
+
+    fn array(&mut self, depth: usize, path: &mut Vec<Segment>) -> Value {
+        let items = self.rng.below(4);
+        let mut values = Vec::with_capacity(items);
+        fo
```

**File**: `crates/core/src/tree/rect.rs` (modified, +4/-0)
```diff
@@ -62,3 +62,7 @@ impl Rect {
 #[cfg(test)]
 #[path = "rect_tests.rs"]
 mod tests;
+
+#[cfg(test)]
+#[path = "rect_property_tests.rs"]
+mod rect_property_tests;
```

**File**: `crates/core/src/tree/rect_property_tests.rs` (added, +348/-0)
```diff
@@ -0,0 +1,348 @@
+//! Properties of geometry validation, hashing, serde and point containment over
+//! generated and adversarial rectangles.
+
+use super::{MAX_GEOMETRY_MAGNITUDE, Rect};
+use crate::Point;
+
+const TRIPLES: usize = 640;
+const ADVERSARIAL: &[f64] = &[
+    f64::NAN,
+    f64::INFINITY,
+    f64::NEG_INFINITY,
+    -0.0,
+    0.0,
+    f64::MAX,
+    f64::MIN,
+    f64::MIN_POSITIVE,
+    f64::EPSILON,
+    5e-324,
+];
+
+struct Rng(u64);
+
+impl Rng {
+    fn new(seed: u64) -> Self {
+        Self(seed | 1)
+    }
+
+    fn next_u64(&mut self) -> u64 {
+        let mut state = self.0;
+        state ^= state << 13;
+        state ^= state >> 7;
+        state ^= state << 17;
+        self.0 = state;
+        state
+    }
+
+    fn below(&mut self, bound: usize) -> usize {
+        (self.next_u64() % bound as u64) as usize
+    }
+
+    fn unit(&mut self) -> f64 {
+        (self.next_u64() >> 11) as f64 / (1_u64 << 53) as f64
+    }
+
+    fn rect(&mut self) -> Rect {
+        let mut rect = Rect {
+            x: 1.0,
+            y: 2.0,
+            width: 3.0,
+            height: 4.0,
+        };
+        for field in [&mut rect.x, &mut rect.y, &mut rect.width, &mut rect.height] {
+            *field = match self.below(6) {
+                0 => 0.0,
+                1 => -(self.unit() * 2_000.0),
+                2 => (self.unit() * 2.0 - 1.0) * 4_000.0,
+                3 => {
+                    if self.below(2) == 0 {
+                        1.0e6
+                    } else {
+                        -1.0e6
+                    }
+                }
+                4 => (self.unit() * 8_000.0).round() * 0.125,
+                _ => (self.unit() * 3_000.0).round() * 0.01,
+            };
+        }
+        rect
+    }
+
+    fn safe_rect(&mut self) -> Rect {
+        let rect = self.rect();
+        if law_safe(&rect) {
+            return rect;
+        }
+        let (x, y) = (self.unit() * 2.0e6 - 1.0e6, self.unit() * 2.0e6 - 1.0e6);
+        Rect {
+            x,
+            y,
+            width: self.unit() * 1_000.0,
+            height: self.unit() * 1_000.0,
+        }
+    }
+}
+
+fn law_safe(rect: &Rect) -> bool {
+    [rect.x, rect.y, rect.width, rect.height]
+        .iter()
+        .all(|v| v.is_finite())
+        && rect.x.abs() <= 1.0e6
+        && rect.y.abs() <= 1.0e6
+        && (0.0..=2_500.0).contains(&rect.width)
+        && (0.0..=2_500.0).contains(&rect.height)
+}
+
+fn intersect(left: &Rect, right: &Rect) -> Rect {
+    let x = left.x.max(right.x);
+    let y = left.y.max(right.y);
+    Rect {
+        x,
+        y,
+        width: (left.x + left.width).min(right.x + right.width) - x,
+        height: (left.y + left.height).min(right.y + right.height) - y,
+    }
+}
+
+fn points(left: &Rect, right: &Rect) -> Vec<Point> {
+    let xs = [
+        left.x,
+        right.x,
+        left.x + left.width,
+        right.x + right.width,
+        (left.x + right.x) / 2.0,
+        left.x - 1.0,
+        -0.0,
+    ];
+    let ys = [
+        left.y,
+        right.y,
+        left.y + left.height,
+        right.y + right.height,
+        left.y + left.height - 0.5,
+        -0.0,
+    ];
+    xs.iter()
+        .flat_map(|x| ys.iter().map(|y| Point { x: *x, y: *y }))
+        .collect()
+}
+
+#[test]
+fn intersection_laws_hold_for_every_generated_triple() {
+    let mut rng = Rng::new(0x5eed_1234);
+    let mut checked = 0_usize;
+    for index in 0..TRIPLES {
+        let (a, b, c) = (rng.safe_rect(), rng.safe_rect(), rng.safe_rect());
+        if !(law_safe(&a) && law_safe(&b) && law_safe(&c)) {
+            continue;
+        }
+        checked += 1;
+        let meet = intersect(&a, &b);
+        let swapped = intersect(&b, &a);
+        let again = intersect(&a, &a);
+        let left = intersect(&meet, &c);
+        let right = intersect(&a, &intersect(&b, &c));
+        let nothing = Rect {
+            x: 0.0,
+            y: 0.0,
+            width: 0.0,
+            height: 0.0,
+        };
+        let mut flat = a;
+        flat.height = 0.0;
+        for point in points(&a, &b) {
+            let both = a.contains(&point) && b.contains(&point);
+            let all = both && c.contains(&point);
+            let inside = [
+                meet.contains(&point),
+                swapped.contains(&point),
+                again.contains(&point),
+                left.contains(&point),
+                right.contains(&point),
+            ];
+            let expected = [both, both, a.contains(&point), all, all];
+            assert_eq!(inside, expected, "triple {index} at {point:?}");
+            assert!(both || !meet.contains(&point), "monotone {index}");
+            assert!(!intersect(&a, &nothing).contains(&point), "empty absorbs");
+            assert!(!intersect(&a, &flat).contains(&point), "flat absorbs");
+        }
+        let edges = [
+            Point {
+                x: a.x + a.width,
+                y: a.y,
+            },
+
```

---

### Incident Patch 3: `2746c8d7` (2026-12-16)
**Commit Message**: perf(macos): poll renderer readiness instead of fixed 2s sleep (#971)

* perf(macos): poll renderer readiness instead of sleeping 2s on cold activation

Enabling AXEnhancedUserInterface on a cold web-backed app previously slept
for up to two seconds even when the app published its web surface within
tens of milliseconds.

Poll the window's web surface with a short backoff and return as soon as
it stabilizes (two matching child counts) or when the settle budget expires.

* fix(macos): require two equal child counts before settling renderer readiness

SettleState previously returned Ready after two confirmations even when
child counts were still strictly increasing (e.g. 2 -> 5 -> 9), risking a
partially populated snapshot. Require two consecutive equal non-zero counts
while keeping ENHANCED_SETTLE_CAP as the outer time bound.

* fix(macos): apply renderer activation min budget only to enhanced attribute

AXManualAccessibility does not run the readiness settle poll, so it only needs an unexpired deadline instead of the 50 ms minimum reserved for AXEnhancedUserInterface.

**File**: `crates/macos/src/system/renderer_activation.rs` (modified, +51/-9)
```diff
@@ -2,7 +2,14 @@ use crate::tree::renderer_probe;
 use agent_desktop_core::{AdapterError, Deadline, DeliverySemantics, ErrorCode, ProcessIdentity};
 use std::time::Duration;
 
-const ENHANCED_ACTIVATION_DELAY: Duration = Duration::from_secs(2);
+#[path = "renderer_readiness.rs"]
+mod renderer_readiness;
+
+#[path = "renderer_web_surface.rs"]
+mod renderer_web_surface;
+
+const ENHANCED_SETTLE_CAP: Duration = Duration::from_secs(2);
+const ENHANCED_MIN_BUDGET: Duration = Duration::from_millis(50);
 
 pub(crate) fn activate(process: ProcessIdentity, deadline: Deadline) -> Result<(), AdapterError> {
     let identity =
@@ -37,12 +44,7 @@ fn enable_attribute(
 ) -> Result<(), AdapterError> {
     use core_foundation::{base::TCFType, boolean::CFBoolean, string::CFString};
 
-    let settle_delay = if attribute_name == renderer_probe::ENHANCED {
-        ENHANCED_ACTIVATION_DELAY
-    } else {
-        Duration::ZERO
-    };
-    if deadline.remaining() <= settle_delay {
+    if deadline.remaining() <= minimum_budget(attribute_name) {
         return Err(not_delivered(deadline.timeout_error()));
     }
     let attribute = CFString::new(attribute_name);
@@ -66,7 +68,9 @@ fn enable_attribute(
         )
         .with_disposition(DeliverySemantics::not_delivered()));
     }
-    std::thread::sleep(deadline.remaining().min(settle_delay));
+    if attribute_name == renderer_probe::ENHANCED {
+        renderer_readiness::wait_for_enhanced_readiness(application, deadline);
+    }
     if deadline.is_expired() {
         return Err(deadline
             .timeout_error()
@@ -75,6 +79,17 @@ fn enable_attribute(
     Ok(())
 }
 
+/// The budget a write must have left before it is attempted. Only the enhanced
+/// attribute settles afterwards, so only it reserves a minimum; every other
+/// attribute needs only an unexpired deadline.
+fn minimum_budget(attribute_name: &str) -> Duration {
+    if attribute_name == renderer_probe::ENHANCED {
+        ENHANCED_MIN_BUDGET
+    } else {
+        Duration::ZERO
+    }
+}
+
 fn activation_delivered(
     application: &crate::tree::AXElement,
     attribute: &str,
@@ -138,12 +153,39 @@ mod tests {
     #[test]
     fn enhanced_activation_with_insufficient_budget_never_touches_native_handle() {
         let application = crate::tree::AXElement(std::ptr::null_mut());
-        let deadline = Deadline::after(1_000).unwrap();
+        let deadline = Deadline::after(20).unwrap();
         let error = enable_attribute(&application, renderer_probe::ENHANCED, deadline).unwrap_err();
         assert_eq!(error.code, ErrorCode::Timeout);
         assert_eq!(error.disposition, DeliverySemantics::not_delivered());
     }
 
+    #[test]
+    fn manual_activation_with_expired_deadline_never_touches_native_handle() {
+        let application = crate::tree::AXElement(std::ptr::null_mut());
+        let deadline = Deadline::after(0).unwrap();
+        let error = enable_attribute(&application, renderer_probe::MANUAL, deadline).unwrap_err();
+        assert_eq!(error.code, ErrorCode::Timeout);
+        assert_eq!(error.disposition, DeliverySemantics::not_delivered());
+    }
+
+    #[test]
+    fn only_enhanced_activation_reserves_a_minimum_budget() {
+        assert_eq!(
+            minimum_budget(renderer_probe::ENHANCED),
+            ENHANCED_MIN_BUDGET
+        );
+        assert_eq!(minimum_budget(renderer_probe::MANUAL), Duration::ZERO);
+        let twenty_ms = Duration::from_millis(20);
+        assert!(
+            twenty_ms > minimum_budget(renderer_probe::MANUAL),
+            "a manual write needs time left, not the enhanced minimum"
+        );
+        assert!(
+            twenty_ms <= minimum_budget(renderer_probe::ENHANCED),
+            "an enhanced write needs the budget its settle follows it with"
+        );
+    }
+
     #[test]
     fn reported_success_with_disabled_readback_is_not_activation_success() {
         let application = crate::tree::AXElement(std::ptr::null_mut());
```

**File**: `crates/macos/src/system/renderer_readiness.rs` (added, +84/-0)
```diff
@@ -0,0 +1,84 @@
+//! The settle that follows renderer accessibility activation.
+//!
+//! The activation attribute reads back as enabled long before the renderer has
+//! page content, so the settle watches the web surface itself: it probes with a
+//! short backoff, then confirms a populated surface with a matching observation
+//! before letting the caller read the tree.
+
+use crate::tree::AXElement;
+use agent_desktop_core::Deadline;
+use std::time::Duration;
+
+const BACKOFF: [Duration; 5] = [
+    Duration::from_millis(15),
+    Duration::from_millis(25),
+    Duration::from_millis(40),
+    Duration::from_millis(60),
+    Duration::from_millis(100),
+];
+const STABILIZE_BEAT: Duration = Duration::from_millis(20);
+
+/// What the settle asks of the caller after one observation.
+#[derive(Debug, Clone, Copy, PartialEq, Eq)]
+pub(crate) enum SettleStep {
+    /// Pause this long before observing the web surface again.
+    ProbeAfter(Duration),
+    /// The published surface is populated and stable.
+    Ready,
+}
+
+/// Decides how long to wait between observations of the web surface and when a
+/// populated surface has stopped changing. Pure: it never sleeps itself.
+pub(crate) struct SettleState {
+    slow_probes: usize,
+    populated: Option<usize>,
+}
+
+impl SettleState {
+    pub(crate) fn new() -> Self {
+        Self {
+            slow_probes: 0,
+            populated: None,
+        }
+    }
+
+    /// Folds one observation into the settle: an unpopulated surface climbs the
+    /// backoff, and a populated surface settles once two consecutive
+    /// observations report the same non-zero child count.
+    pub(crate) fn observe(&mut self, probe: Option<usize>) -> SettleStep {
+        let Some(count) = probe.filter(|count| *count > 0) else {
+            self.populated = None;
+            return SettleStep::ProbeAfter(self.next_backoff());
+        };
+        if self.populated == Some(count) {
+            SettleStep::Ready
+        } else {
+            self.populated = Some(count);
+            SettleStep::ProbeAfter(STABILIZE_BEAT)
+        }
+    }
+
+    fn next_backoff(&mut self) -> Duration {
+        let delay = BACKOFF[self.slow_probes.min(BACKOFF.len() - 1)];
+        self.slow_probes = self.slow_probes.saturating_add(1);
+        delay
+    }
+}
+
+/// Holds the caller until the renderer publishes a populated, stable web
+/// surface or the settle cap passes, whichever comes first.
+pub(crate) fn wait_for_enhanced_readiness(application: &AXElement, deadline: Deadline) {
+    let settle = deadline.capped(super::ENHANCED_SETTLE_CAP);
+    let mut state = SettleState::new();
+    while !settle.is_expired() {
+        let probe = super::renderer_web_surface::web_surface_child_count(application, settle);
+        match state.observe(probe) {
+            SettleStep::Ready => return,
+            SettleStep::ProbeAfter(pause) => std::thread::sleep(pause.min(settle.remaining())),
+        }
+    }
+}
+
+#[cfg(test)]
+#[path = "renderer_readiness_tests.rs"]
+mod tests;
```

**File**: `crates/macos/src/system/renderer_readiness_tests.rs` (added, +65/-0)
```diff
@@ -0,0 +1,65 @@
+use super::{SettleState, SettleStep};
+use std::time::Duration;
+
+fn beat(state: &mut SettleState, probe: Option<usize>) -> Duration {
+    match state.observe(probe) {
+        SettleStep::ProbeAfter(delay) => delay,
+        SettleStep::Ready => panic!("an unsettled surface must not settle: {probe:?}"),
+    }
+}
+
+#[test]
+fn an_unpopulated_surface_climbs_the_backoff_and_never_settles() {
+    let mut state = SettleState::new();
+    let expected = [15_u64, 25, 40, 60, 100, 100, 100];
+
+    for milliseconds in expected {
+        assert_eq!(beat(&mut state, None), Duration::from_millis(milliseconds));
+    }
+}
+
+#[test]
+fn a_populated_surface_settles_after_one_confirmation_at_the_same_count() {
+    let mut state = SettleState::new();
+
+    assert_eq!(beat(&mut state, Some(3)), Duration::from_millis(20));
+    assert_eq!(state.observe(Some(3)), SettleStep::Ready);
+}
+
+#[test]
+fn a_surface_still_growing_waits_until_its_count_stabilizes() {
+    let mut state = SettleState::new();
+
+    assert_eq!(beat(&mut state, Some(2)), Duration::from_millis(20));
+    assert_eq!(beat(&mut state, Some(5)), Duration::from_millis(20));
+    assert_eq!(beat(&mut state, Some(9)), Duration::from_millis(20));
+    assert_eq!(state.observe(Some(9)), SettleStep::Ready);
+}
+
+#[test]
+fn a_surface_that_shrinks_is_not_settled_by_its_previous_count() {
+    let mut state = SettleState::new();
+
+    assert_eq!(beat(&mut state, Some(5)), Duration::from_millis(20));
+    assert_eq!(beat(&mut state, Some(3)), Duration::from_millis(20));
+    assert_eq!(state.observe(Some(3)), SettleStep::Ready);
+}
+
+#[test]
+fn a_probe_that_loses_the_surface_returns_to_the_backoff() {
+    let mut state = SettleState::new();
+
+    assert_eq!(beat(&mut state, Some(4)), Duration::from_millis(20));
+    assert_eq!(beat(&mut state, None), Duration::from_millis(15));
+    assert_eq!(beat(&mut state, None), Duration::from_millis(25));
+    assert_eq!(beat(&mut state, Some(4)), Duration::from_millis(20));
+    assert_eq!(state.observe(Some(4)), SettleStep::Ready);
+}
+
+#[test]
+fn a_zero_child_counts_as_unpopulated() {
+    let mut state = SettleState::new();
+
+    assert_eq!(beat(&mut state, Some(0)), Duration::from_millis(15));
+    assert_eq!(beat(&mut state, Some(0)), Duration::from_millis(25));
+}
```

**File**: `crates/macos/src/system/renderer_web_surface.rs` (added, +131/-0)
```diff
@@ -0,0 +1,131 @@
+//! Reads how much of a web surface an application has published.
+//!
+//! `AXEnhancedUserInterface` reads back as enabled before the renderer fills its
+//! tree, so the only proof that hydrating finished is an `AXWebArea` that
+//! reports children. The probe is a small bounded walk from the application's
+//! window, and its cost never depends on the size of the web content.
+
+use crate::tree::AXElement;
+use accessibility_sys::{kAXChildrenAttribute, kAXFocusedWindowAttribute, kAXRoleAttribute};
+use agent_desktop_core::Deadline;
+use core_foundation::{base::TCFType, string::CFString};
+use std::collections::VecDeque;
+use std::time::Duration;
+
+/// How long one observation of the published surface may take.
+const PROBE_BUDGET: Duration = Duration::from_millis(200);
+const MAX_DEPTH: usize = 14;
+const MAX_VISITED: usize = 400;
+
+/// Children below the first `AXWebArea` that has any, or `None` while the
+/// application has published no populated web surface. Never spends more than
+/// `PROBE_BUDGET` of `deadline`, whatever the tree under the window holds.
+pub(crate) fn web_surface_child_count(
+    application: &AXElement,
+    deadline: Deadline,
+) -> Option<usize> {
+    let probe = deadline.capped(PROBE_BUDGET);
+    let mut pending: VecDeque<(AXElement, usize)> = roots(application, probe)
+        .into_iter()
+        .map(|window| (window, 0_usize))
+        .collect();
+    let mut visited = 0_usize;
+    while let Some((element, depth)) = pending.pop_front() {
+        if probe.is_expired() || visited >= MAX_VISITED {
+            return None;
+        }
+        visited += 1;
+        let role = crate::tree::surface_read::string(&element, kAXRoleAttribute, probe)
+            .ok()
+            .flatten();
+        if role.as_deref() == Some("AXWebArea") {
+            if let Some(count) = web_area_child_count(&element, probe) {
+                return Some(count);
+            }
+            continue;
+        }
+        if depth < MAX_DEPTH && can_contain_web_surface(role.as_deref()) {
+            pending.extend(
+                children(&element, probe)
+                    .into_iter()
+                    .map(|child| (child, depth + 1)),
+            );
+        }
+    }
+    None
+}
+
+/// Only container roles can host an `AXWebArea`. Skipping toolbars, menus, and
+/// leaf controls lets the probe pass dense window chrome without hitting the
+/// visit budget before reaching the web view.
+fn can_contain_web_surface(role: Option<&str>) -> bool {
+    !matches!(
+        role,
+        Some(
+            "AXToolbar"
+                | "AXMenuBar"
+                | "AXMenu"
+                | "AXMenuItem"
+                | "AXMenuBarItem"
+                | "AXButton"
+                | "AXMenuButton"
+                | "AXStaticText"
+                | "AXImage"
+                | "AXTextField"
+                | "AXSecureTextField"
+                | "AXTextArea"
+                | "AXSearchField"
+                | "AXCheckBox"
+                | "AXRadioButton"
+                | "AXSwitch"
+                | "AXToggle"
+                | "AXSlider"
+                | "AXScrollBar"
+                | "AXSplitter"
+                | "AXHandle"
+                | "AXValueIndicator"
+                | "AXLink"
+                | "AXHeading"
+                | "AXProgressIndicator"
+                | "AXBusyIndicator"
+                | "AXComboBox"
+                | "AXPopUpButton"
+                | "AXDisclosureTriangle"
+        )
+    )
+}
+
+/// The focused window, or the first window the application lists when it
+/// publishes no focused one.
+fn roots(application: &AXElement, deadline: Deadline) -> Vec<AXElement> {
+    match crate::tree::surface_read::element(application, kAXFocusedWindowAttribute, deadline) {
+        Ok(Some(window)) => vec![window],
+        _ => crate::tree::application_windows::read(application, deadline)
+            .map(|windows| windows.into_iter().take(1).collect())
+            .unwrap_or_default(),
+    }
+}
+
+/// `element`'s child count when this web area has published children. The
+/// count is read without copying them, because a hydrated page can hold
+/// thousands.
+fn web_area_child_count(element: &AXElement, deadline: Deadline) -> Option<usize> {
+    let children = CFString::new(kAXChildrenAttribute);
+    let count = crate::tree::properties::ax_ipc::attribute_value_count(
+        element,
+        children.as_concrete_TypeRef(),
+        deadline,
+    )
+    .ok()?;
+    (count > 0).then_some(count)
+}
+
+fn children(element: &AXElement, deadline: Deadline) -> Vec<AXElement> {
+    crate::tree::query::child_read::read_attribute_children(
+        element,
+        kAXChildrenAttribute,
+        MAX_VISITED,
+        deadline,
+    )
+    .elements
+}
```

#### Recent Merged Pull Requests:
- **PR #977** (2026-12-16): build: enable opt-level=3 for windows/linux crates and drop unused deps (@lahfir)
- **PR #976** (2026-12-16): test(core): add deterministic property tests for rect, trace_sanitize, and post_action (@lahfir)
- **PR #975** (2026-12-16): refactor(core): collapse 10 locator stats micro-files into locator_stats.rs (@lahfir)
- **PR #971** (2026-12-16): perf(macos): poll renderer readiness instead of fixed 2s sleep (@lahfir)
- **PR #943** (2026-12-12): feat(snapshot): add --since to return only what changed (@lahfir)
- **PR #942** (2026-12-12): feat(core): save a compact baseline beside each snapshot (@lahfir)

---

## 3. Empirical Evidence & Compliance Certification
- **Evidence Provenance**: Fetched directly from verified official GitHub REST API.
- **Zero Disk Footprint**: 0 bytes of unnecessary repository bloat stored locally.
- **TOS & Free-Tier Adherence**: Request pace complied with public API guidelines without fee, penalty, or unauthorized scraping.

---

## 4. Promotion & Integration Status
- **Status**: HARVESTED_DEEP_FORENSIC
- **Master Brain Sync**: Auto-committed to local/remote Master Brain repository.


## 3. Application to AI-Builder-Brain Project Construction
- **Applied Blueprints**: `astro-tailwind-v4`, `fullstack-ai-saas`, `universal-native-factory`
- **Regression Shield**: Prevents architectural drift across construction cycles.
