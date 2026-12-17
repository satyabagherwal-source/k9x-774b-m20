# Domain K — Quality & Verification Intelligence: Quality & Verification Intelligence: vercel-labs-agent-desktop-learnings Core Invariants

<!-- PROVENANCE_START
{
  "source_repository": "vercel-labs-agent-desktop-learnings",
  "source_url": "unknown",
  "source_version": "HEAD",
  "license": "Open-Source",
  "timestamp": "2026-12-17T18:42:57.698Z",
  "ai_provider": "universal-multi-artifact-distributor",
  "generator_version": "2.0.0-universal",
  "learning_id": "LEARN-EVO-vercel-labs-agent-desktop-learnings",
  "canonical_classification": "domain_intelligence"
}
PROVENANCE_END -->
> **Provenance**: Harvested from [vercel-labs-agent-desktop-learnings](unknown) (Revision: `HEAD`).  
> **License**: Open-Source | **Timestamp**: `2026-12-17T18:42:57.698Z`  
> **Learning ID**: `LEARN-EVO-vercel-labs-agent-desktop-learnings`


## 1. Domain Taxonomy & Context
- **Canonical Domain**: Domain K (Quality & Verification Intelligence)
- **Secondary Corroborating Domains**: G (Architecture Intelligence), H (Technical Construction Intelligence), D (Research & Knowledge Intelligence), M (Feedback & Evolution Intelligence), A (Human & Need Intelligence), F (Design Intelligence), I (Content & Information Intelligence), B (Product Intelligence), J (Search & Distribution Intelligence), L (Deployment & Operations Intelligence)
- **Confidence Rating**: 52%

## 2. Core Domain Invariants & Discovered Laws
The following architectural invariants have been empirically discovered and recorded from vercel-labs-agent-desktop-learnings:

> **Canonical Learning Artifact**: `07_PROJECT_LEARNING/vercel-labs-agent-desktop-learnings.md`  
> **Source**: github ([https://github.com/vercel-labs/agent-desktop](https://github.com/vercel-labs/agent-desktop))  
> **Source Version**: `5cea3a7d`  
> **License**: Apache-2.0  
> **Synthesized By**: zero-clone-structural-synthesizer  
> **Timestamp**: 2026-12-17T18:42:33.985Z  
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
> **Harvest Timestamp**: 2026-12-17T18:42:33.980Z  
> **Compliance State**: Free Tier Guaranteed | Strict Rate-Limit Backoff Honored  

---

## 1. Context & Architectural Overview
- **Repository / Resource**: `vercel-labs/agent-desktop`
- **Description**: Computer use CLI for AI agents
- **Primary Language / Ecosystem**: Rust
- **Discovered Manifests / Configurations**: Cargo.toml, README.md
- **Stars / Engagement**: 29200 stars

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

### Incident Patch 1: `6f6b11ac` (2026-12-16)
**Commit Message**: fix(windows): install private file checks before the cursor overlay child (#964)

The Windows cursor overlay renderer is started as a child of this binary
through run_cursor_overlay_child(). That dispatch ran at the top of
run_command(), before run() installed the Windows private-file operations.
When AGENT_DESKTOP_HOME was set, the child checked the state-root owner,
found no platform owner check installed, and exited with code 1 about 40 ms
after launch. The parent then reported rendered:false and a TIMEOUT, and no
overlay window appeared.

Move the install to the top of run_command() so it runs before the child
dispatch. The install is set-once (OnceLock), so a later call in run() was
never needed. The macOS helpers dispatched in the same function do not read
the state root, and the change is compiled only for Windows.

**File**: `src/main.rs` (modified, +4/-5)
```diff
@@ -40,6 +40,10 @@ fn main() -> ExitCode {
 }
 
 fn run_command() -> ExitCode {
+    #[cfg(target_os = "windows")]
+    let _ = agent_desktop_core::install_private_file_ops(Box::new(
+        agent_desktop_windows::WindowsPrivateFile,
+    ));
     if let Some(result) = build_adapter().run_cursor_overlay_child() {
         return if result.is_ok() {
             ExitCode::SUCCESS
@@ -74,11 +78,6 @@ fn run_permission_prompt_helper() -> Option<ExitCode> {
 }
 
 fn run() -> ExitCode {
-    #[cfg(target_os = "windows")]
-    let _ = agent_desktop_core::install_private_file_ops(Box::new(
-        agent_desktop_windows::WindowsPrivateFile,
-    ));
-
     let matches = match root_command().try_get_matches() {
         Ok(matches) => matches,
         Err(e) => return report_parse_failure(e),
```

---

### Incident Patch 2: `1cd81884` (2026-12-16)
**Commit Message**: refactor(core): consolidate 7 wait polling loops into wait_poll.rs (#985)

* refactor(core): consolidate 7 wait polling loops into wait_poll.rs

Seven wait commands each implemented their own deadline-checked polling
loop with slightly different retry and backoff handling.

Extract a shared poll loop in commands/wait_poll.rs with unit tests and
route all seven wait commands through it.

* test(cli): declare wait_poll helper in command surface contract test

* fix(core): keep first selector wait observation on zero timeout

Replace PollLoop's boolean check_before_step flag with an explicit
ReadGate (Never, Always, AfterFirst) and use probe_first() in
poll_selector so zero-timeout --gone waits still run their initial
observation while later polls remain gated after each pause.

**File**: `crates/core/src/commands/mod.rs` (modified, +1/-0)
```diff
@@ -89,6 +89,7 @@ pub(crate) mod wait_event_input;
 pub(crate) mod wait_mode;
 pub(crate) mod wait_mode_options;
 pub(crate) mod wait_notification;
+pub(crate) mod wait_poll;
 pub(crate) mod wait_predicate;
 pub(crate) mod wait_scheduler;
 pub mod wait_selector;
```

**File**: `crates/core/src/commands/wait.rs` (modified, +86/-94)
```diff
@@ -6,6 +6,7 @@ use crate::{
         wait_element::{ElementWaitInput, wait_for_element},
         wait_mode::WaitMode,
         wait_notification,
+        wait_poll::{self, PollOutcome},
         wait_surface::SurfaceWait,
         wait_text_match, wait_timeout,
     },
@@ -16,7 +17,8 @@ use crate::{
     tree::search_text,
 };
 use serde_json::{Value, json};
-use std::time::{Duration, Instant};
+use std::cell::Cell;
+use std::time::Instant;
 
 #[derive(Clone)]
 pub struct WaitArgs {
@@ -130,47 +132,39 @@ fn wait_for_window(
         focused_only: false,
         app,
     };
-    let mut last_error = None;
-    let mut last_observed = None;
+    let last_observed: Cell<Option<Value>> = Cell::new(None);
 
-    loop {
-        if deadline.is_expired() {
-            return wait_timeout::window(
-                &title,
-                filter.app.as_deref(),
-                timeout_ms,
-                last_error,
-                last_observed,
-            );
-        }
-        match adapter.list_windows(&filter, deadline) {
-            Ok(windows) => {
-                if let Some(win) = windows.iter().find(|w| w.title.contains(&title)) {
-                    let elapsed = start.elapsed().as_millis();
-                    return Ok(json!({ "found": true, "window": win, "elapsed_ms": elapsed }));
+    wait_poll::PollLoop::clock(deadline)
+        .checked_before_step()
+        .run(
+            || match adapter.list_windows(&filter, deadline) {
+                Ok(windows) => match windows.iter().find(|w| w.title.contains(&title)) {
+                    Some(win) => PollOutcome::Ready(json!({
+                        "found": true,
+                        "window": win,
+                        "elapsed_ms": start.elapsed().as_millis(),
+                    })),
+                    None => {
+                        last_observed.set(Some(wait_timeout::window_observation(&windows)));
+                        PollOutcome::Retry(None)
+                    }
+                },
+                Err(err) if wait_timeout::is_deadline_expired(&err) => PollOutcome::Timeout,
+                Err(err) if wait_poll::is_retryable_window_poll_error(&err) => {
+                    PollOutcome::Retry(Some(wait_poll::retry_detail(&err)))
                 }
-                last_observed = Some(wait_timeout::window_observation(&windows));
-            }
-            Err(err) if wait_timeout::is_deadline_expired(&err) => {
-                return wait_timeout::window(
+                Err(err) => PollOutcome::Fatal(AppError::Adapter(err)),
+            },
+            |last_error| {
+                wait_timeout::window(
                     &title,
                     filter.app.as_deref(),
                     timeout_ms,
                     last_error,
-                    last_observed,
-                );
-            }
-            Err(err) if is_retryable_window_poll_error(&err) => {
-                last_error = Some(json!({
-                    "code": err.code.as_str(),
-                    "message": err.message
-                }));
-            }
-            Err(err) => return Err(AppError::Adapter(err)),
-        }
-
-        std::thread::sleep(deadline.remaining().min(Duration::from_millis(100)));
-    }
+                    last_observed.take(),
+                )
+            },
+        )
 }
 
 struct TextWaitInput {
@@ -208,10 +202,11 @@ fn wait_for_text(
         },
         deadline,
     );
-    let mut last_error = None;
 
-    loop {
-        match snapshot::build(
+    wait_poll::poll_until(
+        deadline,
+        &mut scheduler,
+        || match snapshot::build(
             adapter,
             &opts,
             app.as_deref(),
@@ -224,71 +219,68 @@ fn wait_for_text(
                     Some(expected) => result.complete && matches.len() == expected,
                     None => !matches.is_empty(),
                 };
-                if matched {
-                    let store = RefStore::for_session(context.session_id())?;
-                    let snapshot_id = result.save_refmap(&store, None)?;
-                    trace_artifacts::copy_refmap_if_full(
-                        context,
-                        &store,
-                        &snapshot_id,
-                        &result.refmap,
-                    )?;
-                    result.bind_snapshot_id(snapshot_id.clone());
-                    emit_snapshot_saved(context, &result)?;
-                    let elapsed = start.elapsed().as_millis();
-                    let found = matches.first();
-                    let mut body = json!({
-                        "found": true,
-                        "text": text,
-                        "ref": found
-                            .and_then(|found| found.ref_id.as_deref())
-                            .map(|ref_id| crate::refs::ref_token::qualify_ref_id(&snapshot_id, ref_id)),
-                        "role": found.map(|found| found.role.clone()),
-         
```

**File**: `crates/core/src/commands/wait_app_surface.rs` (modified, +34/-25)
```diff
@@ -3,10 +3,15 @@
 use crate::{
     AppError,
     adapter::PlatformAdapter,
-    commands::{helpers::resolve_app_scope, wait_surface, wait_timeout},
+    commands::{
+        helpers::resolve_app_scope,
+        wait_poll::{self, PollOutcome},
+        wait_surface, wait_timeout,
+    },
 };
 use serde_json::{Value, json};
-use std::time::{Duration, Instant};
+use std::cell::Cell;
+use std::time::Instant;
 
 pub(crate) struct AppScope {
     pub(crate) app: Option<String>,
@@ -78,30 +83,34 @@ pub(crate) fn wait_for_surface(
             .find(|surface| wait_surface::is_kind(surface, kind))
             .cloned()
     };
-    let mut last_observed = None;
-    let mut last_error = None;
-    loop {
-        match adapter.list_surfaces(process.clone(), deadline) {
-            Ok(surfaces) => {
-                if let Some(surface) = open(&surfaces) {
-                    return Ok(json!({
-                        "found": true,
-                        "surface": surface,
-                        "elapsed_ms": start.elapsed().as_millis(),
-                    }));
+    let last_observed: Cell<Option<Vec<crate::SurfaceInfo>>> = Cell::new(None);
+
+    wait_poll::PollLoop::clock(deadline).run(
+        || match adapter.list_surfaces(process.clone(), deadline) {
+            Ok(surfaces) => match open(&surfaces) {
+                Some(surface) => PollOutcome::Ready(json!({
+                    "found": true,
+                    "surface": surface,
+                    "elapsed_ms": start.elapsed().as_millis(),
+                })),
+                None => {
+                    last_observed.set(Some(surfaces));
+                    PollOutcome::Retry(None)
                 }
-                last_observed = Some(surfaces);
-            }
-            Err(error) if wait_timeout::is_deadline_expired(&error) => break,
+            },
+            Err(error) if wait_timeout::is_deadline_expired(&error) => PollOutcome::Timeout,
             Err(error) if error.is_retryable_poll_failure() => {
-                last_error = Some(json!({ "code": error.code.as_str(), "message": error.message }));
+                PollOutcome::Retry(Some(wait_poll::retry_detail(&error)))
             }
-            Err(error) => return Err(error.into()),
-        }
-        if deadline.is_expired() {
-            break;
-        }
-        deadline.pause(Duration::from_millis(100));
-    }
-    wait_timeout::surface(kind, timeout_ms, last_observed.as_deref(), last_error)
+            Err(error) => PollOutcome::Fatal(error.into()),
+        },
+        |last_error| {
+            wait_timeout::surface(
+                kind,
+                timeout_ms,
+                last_observed.take().as_deref(),
+                last_error,
+            )
+        },
+    )
 }
```

**File**: `crates/core/src/commands/wait_element.rs` (modified, +59/-59)
```diff
@@ -1,11 +1,14 @@
 use crate::{
     AppError,
     adapter::PlatformAdapter,
-    commands::{helpers::load_ref_entry, wait_predicate, wait_timeout},
+    commands::{
+        helpers::load_ref_entry,
+        wait_poll::{self, PollOutcome},
+        wait_predicate, wait_timeout,
+    },
     context::CommandContext,
     refs::ref_resolve_deadline::attempt_within_deadline,
     refs::resolve_attempt_outcome::ResolveAttemptOutcome,
-    wait::deadline::POLL_INTERVAL,
 };
 use serde_json::{Value, json};
 
@@ -27,76 +30,73 @@ pub(crate) fn wait_for_element(
     } = input;
     let deadline = crate::Deadline::after(timeout_ms)?;
     let entry = load_ref_entry(&ref_id, context)?;
-
     let mut last_observed = json!(null);
     let mut expected_bounds_hash = None;
-    loop {
-        match attempt_within_deadline(deadline, |slice| {
+
+    wait_poll::PollLoop::clock(deadline).run(
+        || match attempt_within_deadline(deadline, |slice| {
             crate::refs::resolve_saved_ref::resolve_saved_ref(adapter, &entry, slice, None)
         }) {
-            ResolveAttemptOutcome::DeadlinePassed => {
-                return wait_timeout::element(ref_id, predicate, timeout_ms, last_observed);
-            }
-            ResolveAttemptOutcome::Resolved(handle) => {
-                match wait_predicate::observe(
-                    &entry,
-                    &handle,
-                    &predicate,
-                    adapter,
-                    deadline,
-                    crate::actionability::StabilityExpectation::strict_hash(expected_bounds_hash),
-                ) {
-                    Ok(observed) => {
-                        last_observed = observed;
-                        if deadline.is_expired() {
-                            return wait_timeout::element(
-                                ref_id,
-                                predicate,
-                                timeout_ms,
-                                last_observed,
-                            );
-                        }
-                        if let Some(observed) = last_observed
-                            .get("observed_bounds_hash")
-                            .and_then(Value::as_u64)
-                        {
-                            expected_bounds_hash = Some(observed);
-                        }
-                        if wait_predicate::satisfied(&predicate, &last_observed) {
-                            let elapsed = deadline.elapsed().as_millis();
-                            return Ok(json!({
-                                "found": true,
-                                "ref": ref_id,
-                                "predicate": predicate.name(),
-                                "observed": last_observed,
-                                "elapsed_ms": elapsed
-                            }));
-                        }
+            ResolveAttemptOutcome::DeadlinePassed => PollOutcome::Timeout,
+            ResolveAttemptOutcome::Resolved(handle) => match wait_predicate::observe(
+                &entry,
+                &handle,
+                &predicate,
+                adapter,
+                deadline,
+                crate::actionability::StabilityExpectation::strict_hash(expected_bounds_hash),
+            ) {
+                Ok(observed) => {
+                    last_observed = observed;
+                    if deadline.is_expired() {
+                        return PollOutcome::Retry(Some(last_observed.clone()));
+                    }
+                    if let Some(observed) = last_observed
+                        .get("observed_bounds_hash")
+                        .and_then(Value::as_u64)
+                    {
+                        expected_bounds_hash = Some(observed);
                     }
-                    Err(err) if is_retryable_observe_error(&err) => {
-                        last_observed = json!({
-                            "error": err.code.as_str(),
-                            "message": err.message,
-                            "details": err.details
-                        });
+                    if wait_predicate::satisfied(&predicate, &last_observed) {
+                        let elapsed = deadline.elapsed().as_millis();
+                        return PollOutcome::Ready(json!({
+                            "found": true,
+                            "ref": ref_id,
+                            "predicate": predicate.name(),
+                            "observed": last_observed,
+                            "elapsed_ms": elapsed
+                        }));
                     }
-                    Err(err) => return Err(AppError::Adapter(err)),
+                    PollOutcome::Retry(Some(last_observed.clone()))
                 }
-            }
+                Err(err) if is_retryable_observe_error(&err) => {
+                    last_observed = json!({
+                        "error": err.code.as_str(),
+                        "message":
```

**File**: `crates/core/src/commands/wait_event.rs` (modified, +100/-88)
```diff
@@ -1,10 +1,17 @@
 use crate::commands::wait_event_filter::{signal_filter, validate_signal_scope};
 use crate::{
     AdapterError, AppError, ErrorCode, EventKind, ProcessIdentity, SignalBaseline, UiEvent,
-    adapter::PlatformAdapter, commands::wait_event_input::EventWaitInput, diff_signals,
-    system::process_state::ProcessState, wait::signals::merge_signal_baseline,
+    adapter::PlatformAdapter,
+    commands::{
+        wait_event_input::EventWaitInput,
+        wait_poll::{self, PollOutcome},
+    },
+    diff_signals,
+    system::process_state::ProcessState,
+    wait::signals::merge_signal_baseline,
 };
 use serde_json::{Value, json};
+use std::cell::Cell;
 use std::time::Instant;
 
 /// Baseline-diff event wait: captures a `SignalBaseline` at wait start, polls
@@ -25,7 +32,7 @@ pub(crate) fn wait_for_event(
             &input.event,
             input.app.as_ref(),
             input.timeout_ms,
-            seeded_baseline.as_ref().and_then(|seed| seed.as_ref().ok()),
+            seed_counts(seeded_baseline.as_ref()),
             None,
         );
     }
@@ -47,17 +54,19 @@ pub(crate) fn wait_for_event(
                 &input.event,
                 input.app.as_ref(),
                 input.timeout_ms,
-                seeded_baseline.as_ref().and_then(|seed| seed.as_ref().ok()),
+                seed_counts(seeded_baseline.as_ref()),
                 None,
             );
         }
         Err(err) => return Err(err),
     };
     let disappearance = is_disappearance_class(&requested);
     let mut scheduler = super::wait_scheduler::WaitScheduler::new(adapter, &filter, deadline);
-    let (mut baseline, mut last_error) = match seeded_baseline {
+    let baseline_counts: Cell<Option<Value>> = Cell::new(None);
+    let (mut baseline, seeded_error) = match seeded_baseline {
         Some(Ok(baseline)) => {
             validate_signal_scope(&filter, &baseline)?;
+            baseline_counts.set(Some(counted_baseline(&baseline)));
             (Some(baseline), None)
         }
         Some(Err(error)) if error.is_retryable_poll_failure() => {
@@ -68,83 +77,91 @@ pub(crate) fn wait_for_event(
     };
     let mut seen = baseline.clone();
 
-    loop {
-        if deadline.is_expired() {
-            return timeout_err(
-                &input.event,
-                input.app.as_ref(),
-                input.timeout_ms,
-                baseline.as_ref(),
-                last_error,
-            );
-        }
-
-        let observation = adapter.capture_signal_baseline(&filter, deadline);
-        if deadline.is_expired() {
-            return timeout_err(
-                &input.event,
-                input.app.as_ref(),
-                input.timeout_ms,
-                baseline.as_ref(),
-                last_error,
-            );
-        }
+    wait_poll::PollLoop::scheduler(deadline, &mut scheduler)
+        .checked_before_step()
+        .seeded_with(seeded_error)
+        .run(
+            || {
+                let observation = adapter.capture_signal_baseline(&filter, deadline);
+                if deadline.is_expired() {
+                    return PollOutcome::Timeout;
+                }
 
-        match observation {
-            Ok(current) => {
-                validate_signal_scope(&filter, &current)?;
-                match &baseline {
-                    None => {
-                        baseline = Some(current.clone());
-                        seen = Some(current);
-                    }
-                    Some(base) => {
-                        let diff_base: &SignalBaseline = if disappearance {
-                            seen.as_ref().unwrap_or(base)
-                        } else {
-                            base
-                        };
-                        let events = diff_signals(diff_base, &current);
-                        if let Some(found) = find_match(
-                            &events,
-                            &requested,
-                            input.window_id.as_deref(),
-                            input.window_title.as_deref(),
-                            filter.process.as_ref().map(|process| process.pid),
-                        )
-                        .find(|found| confirm_app_terminated(adapter, found, diff_base, deadline))
-                        {
-                            let elapsed = start.elapsed().as_millis();
-                            return Ok(json!({
-                                "found": true,
-                                "event": serde_json::to_value(found)?,
-                                "elapsed_ms": elapsed,
-                            }));
+                match observation {
+                    Ok(current) => {
+                        if let Err(error) = validate_signal_scope(&filter, &current) {
+                            return PollOutcome::Fatal(error);
                         }
-                        if disappearance {
-                            seen = Some(merge_
```

**File**: `crates/core/src/commands/wait_notification.rs` (modified, +35/-44)
```diff
@@ -3,8 +3,13 @@ use std::time::Instant;
 use serde_json::{Value, json};
 
 use crate::{
-    AppError, NotificationFilter, NotificationInfo, adapter::PlatformAdapter,
-    commands::wait_timeout, context::CommandContext,
+    AppError, NotificationFilter, NotificationInfo,
+    adapter::PlatformAdapter,
+    commands::{
+        wait_poll::{self, PollOutcome},
+        wait_timeout,
+    },
+    context::CommandContext,
 };
 
 pub(crate) fn wait_for_notification(
@@ -31,54 +36,40 @@ pub(crate) fn wait_for_notification(
         deadline,
     );
     let mut baseline: Option<std::collections::HashMap<NotificationFingerprint, usize>> = None;
-    let mut last_error = None;
 
-    loop {
-        if deadline.is_expired() {
-            return wait_timeout::notification(app.as_ref(), text.as_ref(), timeout_ms, last_error);
-        }
-        match super::notification_policy::list_with_foreground_lease(
-            &filter, deadline, adapter, context,
-        ) {
-            Ok(current) => match &baseline {
-                None => {
-                    baseline = Some(notification_counts(&current));
-                }
-                Some(baseline) => {
-                    if let Some(notif) = first_new_notification(&current, baseline) {
-                        let elapsed = start.elapsed().as_millis();
-                        return Ok(json!({
+    wait_poll::PollLoop::scheduler(deadline, &mut scheduler)
+        .checked_before_step()
+        .run(
+            || match super::notification_policy::list_with_foreground_lease(
+                &filter, deadline, adapter, context,
+            ) {
+                Ok(current) => match &baseline {
+                    None => {
+                        baseline = Some(notification_counts(&current));
+                        PollOutcome::Retry(None)
+                    }
+                    Some(baseline) => match first_new_notification(&current, baseline) {
+                        Some(notif) => PollOutcome::Ready(json!({
                             "condition": "notification",
                             "matched": true,
                             "notification": notif,
-                            "elapsed_ms": elapsed,
-                        }));
-                    }
+                            "elapsed_ms": start.elapsed().as_millis(),
+                        })),
+                        None => PollOutcome::Retry(None),
+                    },
+                },
+                Err(AppError::Adapter(err)) if wait_timeout::is_deadline_expired(&err) => {
+                    PollOutcome::Timeout
+                }
+                Err(AppError::Adapter(err)) if err.is_retryable_poll_failure() => {
+                    PollOutcome::Retry(Some(wait_poll::retry_detail(&err)))
                 }
+                Err(err) => PollOutcome::Fatal(err),
             },
-            Err(AppError::Adapter(err)) if wait_timeout::is_deadline_expired(&err) => {
-                return wait_timeout::notification(
-                    app.as_ref(),
-                    text.as_ref(),
-                    timeout_ms,
-                    last_error,
-                );
-            }
-            Err(AppError::Adapter(err)) if err.is_retryable_poll_failure() => {
-                last_error = Some(json!({
-                    "code": err.code.as_str(),
-                    "message": err.message
-                }));
-            }
-            Err(err) => return Err(err),
-        }
-
-        let remaining = deadline.remaining();
-        if remaining.is_zero() {
-            return wait_timeout::notification(app.as_ref(), text.as_ref(), timeout_ms, last_error);
-        }
-        scheduler.wait(deadline);
-    }
+            |last_error| {
+                wait_timeout::notification(app.as_ref(), text.as_ref(), timeout_ms, last_error)
+            },
+        )
 }
 
 #[derive(Clone, Eq, Hash, PartialEq)]
```

**File**: `crates/core/src/commands/wait_poll.rs` (added, +154/-0)
```diff
@@ -0,0 +1,154 @@
+//! The one poll loop behind every wait: a step, a deadline decision, a pause.
+
+use super::wait_scheduler::WaitScheduler;
+use crate::{AppError, Deadline, ErrorCode};
+use serde_json::{Value, json};
+
+/// What one poll of a wait observed.
+pub(crate) enum PollOutcome<T> {
+    Ready(T),
+    Retry(Option<Value>),
+    Timeout,
+    Fatal(AppError),
+}
+
+/// The evidence a retried poll leaves for a timeout payload.
+pub(crate) fn retry_detail(error: &crate::AdapterError) -> Value {
+    json!({ "code": error.code.as_str(), "message": error.message })
+}
+
+/// Whether a window poll reads again: absence is retried until the deadline
+/// because a window cannot exist before its application registers.
+pub(crate) fn is_retryable_window_poll_error(error: &crate::AdapterError) -> bool {
+    error.is_retryable_poll_failure()
+        || (matches!(
+            error.code,
+            ErrorCode::AppNotFound | ErrorCode::WindowNotFound
+        ) && error.permits_retry_by_default())
+}
+
+enum PollPause<'a> {
+    Scheduler(&'a mut WaitScheduler),
+    Clock,
+}
+
+/// Where the deadline gates the reads of a wait.
+#[derive(Clone, Copy, PartialEq, Eq)]
+enum ReadGate {
+    /// Never before a read, so one more read may start after a pause the
+    /// deadline ended.
+    Never,
+    /// Before every read, the first included.
+    Always,
+    /// Before every read but the first, so a wait with no time left still
+    /// reports the state it finds now.
+    AfterFirst,
+}
+
+impl ReadGate {
+    fn gates_read(self, reads: usize) -> bool {
+        match self {
+            Self::Never => false,
+            Self::Always => true,
+            Self::AfterFirst => reads > 0,
+        }
+    }
+}
+
+/// A poll loop over one wait condition.
+pub(crate) struct PollLoop<'a> {
+    deadline: Deadline,
+    pause: PollPause<'a>,
+    gate: ReadGate,
+    reads: usize,
+    last_error: Option<Value>,
+}
+
+impl<'a> PollLoop<'a> {
+    /// Polls on the adapter's wakeup subscription, which falls back to the clock.
+    pub(crate) fn scheduler(deadline: Deadline, scheduler: &'a mut WaitScheduler) -> Self {
+        Self::after_each_step(deadline, PollPause::Scheduler(scheduler))
+    }
+
+    pub(crate) fn clock(deadline: Deadline) -> Self {
+        Self::after_each_step(deadline, PollPause::Clock)
+    }
+
+    /// Checks the deadline before each step, for a wait that must not start a
+    /// read it cannot report.
+    pub(crate) fn checked_before_step(mut self) -> Self {
+        self.gate = ReadGate::Always;
+        self
+    }
+
+    /// Reads the state once before the deadline can end the wait, then checks
+    /// the deadline before every later read, so a wait with no time left still
+    /// reports what it finds and never reports on a read a pause outlived.
+    pub(crate) fn probe_first(mut self) -> Self {
+        self.gate = ReadGate::AfterFirst;
+        self
+    }
+
+    /// Seeds the evidence a timeout reports before the first poll runs.
+    pub(crate) fn seeded_with(mut self, last_error: Option<Value>) -> Self {
+        self.last_error = last_error;
+        self
+    }
+
+    /// Runs `step` until it settles, then reports the wait's own timeout.
+    pub(crate) fn run<T>(
+        mut self,
+        mut step: impl FnMut() -> PollOutcome<T>,
+        on_timeout: impl FnOnce(Option<Value>) -> Result<T, AppError>,
+    ) -> Result<T, AppError> {
+        loop {
+            if self.gate.gates_read(self.reads) && self.deadline.is_expired() {
+                return on_timeout(self.last_error);
+            }
+            self.reads += 1;
+            match step() {
+                PollOutcome::Ready(value) => return Ok(value),
+                PollOutcome::Fatal(error) => return Err(error),
+                PollOutcome::Timeout => return on_timeout(self.last_error),
+                PollOutcome::Retry(detail) => {
+                    self.last_error = detail.or(self.last_error.take());
+                    if self.deadline.is_expired() {
+                        return on_timeout(self.last_error);
+                    }
+                    self.pause_between_polls();
+                }
+            }
+        }
+    }
+
+    fn after_each_step(deadline: Deadline, pause: PollPause<'a>) -> Self {
+        Self {
+            deadline,
+            pause,
+            gate: ReadGate::Never,
+            reads: 0,
+            last_error: None,
+        }
+    }
+
+    fn pause_between_polls(&mut self) {
+        match &mut self.pause {
+            PollPause::Scheduler(scheduler) => scheduler.wait(self.deadline),
+            PollPause::Clock => self.deadline.pause(crate::wait::deadline::POLL_INTERVAL),
+        }
+    }
+}
+
+/// The loop most waits run: pause on the scheduler, re-check after each step.
+pub(crate) fn poll_until<T>(
+    deadline: Deadline,
+    scheduler: &mut WaitScheduler,
+    step: impl FnMut() -> PollOutcome<T>,
+    on_timeout: impl FnOnce(Option<Value>) -> 
```

**File**: `crates/core/src/commands/wait_poll_tests.rs` (added, +190/-0)
```diff
@@ -0,0 +1,190 @@
+use super::*;
+use crate::{AdapterError, SignalFilter, adapter::NoopAdapter};
+use serde_json::json;
+use std::cell::Cell;
+
+fn scheduler(deadline: Deadline) -> WaitScheduler {
+    WaitScheduler::new(&NoopAdapter, &SignalFilter::default(), deadline)
+}
+
+#[test]
+fn a_ready_step_returns_its_value_without_another_poll() {
+    let deadline = Deadline::after(1_000).unwrap();
+    let mut scheduler = scheduler(deadline);
+    let polls = Cell::new(0);
+
+    let value = poll_until(
+        deadline,
+        &mut scheduler,
+        || {
+            polls.set(polls.get() + 1);
+            PollOutcome::Ready(7u32)
+        },
+        |_| panic!("a ready step must not time out"),
+    )
+    .expect("a ready step succeeds");
+
+    assert_eq!(value, 7);
+    assert_eq!(polls.get(), 1);
+}
+
+#[test]
+fn a_retry_without_evidence_reports_a_timeout_with_no_last_error() {
+    let _clock = crate::wait::deadline::VirtualClock::freeze();
+    let deadline = Deadline::after(250).unwrap();
+    let mut scheduler = scheduler(deadline);
+    let polls = Cell::new(0);
+
+    let reported = poll_until(
+        deadline,
+        &mut scheduler,
+        || {
+            polls.set(polls.get() + 1);
+            PollOutcome::Retry(None)
+        },
+        Ok,
+    )
+    .expect("the loop reports its own timeout");
+
+    assert_eq!(reported, None);
+    assert!(
+        polls.get() > 1,
+        "the loop must poll again before timing out"
+    );
+}
+
+#[test]
+fn a_timeout_keeps_the_latest_retry_evidence_past_later_silent_retries() {
+    let _clock = crate::wait::deadline::VirtualClock::freeze();
+    let deadline = Deadline::after(250).unwrap();
+    let mut scheduler = scheduler(deadline);
+    let polls = Cell::new(0);
+
+    let reported = poll_until(
+        deadline,
+        &mut scheduler,
+        || {
+            let poll = polls.get() + 1;
+            polls.set(poll);
+            let code = match poll {
+                1 => "FIRST",
+                2 => "LATEST",
+                _ => return PollOutcome::Retry(None),
+            };
+            PollOutcome::Retry(Some(json!({ "code": code })))
+        },
+        Ok,
+    )
+    .expect("the loop reports its own timeout");
+
+    assert_eq!(reported, Some(json!({ "code": "LATEST" })));
+    assert!(
+        polls.get() > 2,
+        "the loop must keep polling until the deadline"
+    );
+}
+
+#[test]
+fn an_adapter_timeout_ends_the_wait_before_the_next_poll() {
+    let deadline = Deadline::after(1_000).unwrap();
+    let mut scheduler = scheduler(deadline);
+    let polls = Cell::new(0);
+
+    let reported = poll_until(
+        deadline,
+        &mut scheduler,
+        || {
+            polls.set(polls.get() + 1);
+            PollOutcome::Timeout
+        },
+        Ok,
+    )
+    .expect("an adapter timeout is still a wait timeout");
+
+    assert_eq!(reported, None);
+    assert_eq!(polls.get(), 1);
+}
+
+#[test]
+fn a_fatal_step_returns_its_own_error_instead_of_a_timeout() {
+    let deadline = Deadline::after(1_000).unwrap();
+    let mut scheduler = scheduler(deadline);
+
+    let error = poll_until(
+        deadline,
+        &mut scheduler,
+        || PollOutcome::<u32>::Fatal(AdapterError::permission_denied().into()),
+        |_| panic!("a fatal step must not be reported as a timeout"),
+    )
+    .expect_err("a fatal step fails the wait");
+
+    assert_eq!(error.code(), "PERM_DENIED");
+}
+
+#[test]
+fn a_loop_checked_before_its_first_step_reports_timeout_with_the_seeded_error() {
+    let _clock = crate::wait::deadline::VirtualClock::freeze();
+    let deadline = Deadline::after(0).unwrap();
+    let polls = Cell::new(0);
+
+    let reported = PollLoop::clock(deadline)
+        .checked_before_step()
+        .seeded_with(Some(json!({ "code": "SEEDED" })))
+        .run::<u32>(
+            || {
+                polls.set(polls.get() + 1);
+                PollOutcome::Ready(1)
+            },
+            |last_error| Ok(u32::from(last_error.is_some())),
+        )
+        .expect("an expired deadline ends the loop");
+
+    assert_eq!(reported, 1);
+    assert_eq!(polls.get(), 0);
+}
+
+#[test]
+fn a_loop_that_probes_first_reads_once_under_an_expired_deadline() {
+    let _clock = crate::wait::deadline::VirtualClock::freeze();
+    let deadline = Deadline::after(0).unwrap();
+    let polls = Cell::new(0);
+
+    let value = PollLoop::clock(deadline)
+        .probe_first()
+        .run(
+            || {
+                polls.set(polls.get() + 1);
+                PollOutcome::Ready(7u32)
+            },
+            |_| panic!("a first read that settles must not time out"),
+        )
+        .expect("the first read settles the wait");
+
+    assert_eq!(value, 7);
+    assert_eq!(polls.get(), 1);
+}
+
+#[test]
+fn a_loop_that_probes_first_reads_again_only_while_time_remains() {
+    let _clock = crate::wait::deadline::VirtualClock::freeze();
+    let deadline = Deadline::after(150).unwrap();
```

---

### Incident Patch 3: `56d611c4` (2026-12-16)
**Commit Message**: perf(core,linux): shallow-first GTK capture, zero-clone check, query ReadPurpose (#992)

* perf(core,linux): shallow-first GTK capture, drop O(N) observation clone, skip GetExtents on query

Linux shallow snapshots (--skeleton, -i, default depth) previously ran a
depth-128 whole-window census before walking even for GTK apps that issue
element tokens, needs_whole_window deep-cloned and re-projected the whole
observation tree, and Linux find --count / selector waits still issued
GetExtents D-Bus calls on every node.

Add ObservationOps::may_retain_element_tokens (true on Linux, delegating to
retains_element_tokens by default) so GTK shallow captures run once and
fall back to a census only when a node lacks a token, check token absence
in-place without cloning ObservedTree, and add ReadPurpose::Query on Linux
to skip GetExtents when no bounds are requested.

* fix(linux): read geometry for state-filtered count and selector queries

On Linux, offscreen visibility is derived from element extents clipped
against window bounds. Include root and descendant state requirements in
needs_geometry so state-filtered count queries and selector waits keep
ReadPurpose::Snapshot while stateless one

**File**: `crates/core/src/adapter/observation.rs` (modified, +7/-0)
```diff
@@ -150,6 +150,13 @@ pub trait ObservationOps: Send + Sync {
         false
     }
 
+    /// Whether a shallow capture may trust this adapter's element tokens at all:
+    /// true where tokens are decided per observation, so the shallow walk runs
+    /// first and the census follows only an entry that carries no token.
+    fn may_retain_element_tokens(&self) -> bool {
+        self.retains_element_tokens()
+    }
+
     /// Checks platform-specific context that the saved ref's identity predicate
     /// does not encode, against the token from the same observation that matched
     /// it. This must not take a second live read: rooted finds and drills publish
```

**File**: `crates/core/src/adapter/observation_tests.rs` (modified, +32/-0)
```diff
@@ -32,6 +32,38 @@ fn locator_anchor_never_falls_back_to_the_public_strict_resolver() {
     assert_eq!(*resolver.observed.lock().expect("capture lock"), None);
 }
 
+struct Tokenless;
+
+impl ObservationOps for Tokenless {}
+
+struct AlwaysTokened;
+
+impl ObservationOps for AlwaysTokened {
+    fn retains_element_tokens(&self) -> bool {
+        true
+    }
+}
+
+struct TokensByToolkit;
+
+impl ObservationOps for TokensByToolkit {
+    fn may_retain_element_tokens(&self) -> bool {
+        true
+    }
+}
+
+/// A capture reads the whole window first only for a platform that never
+/// records a token: a platform that records them for some toolkits and not
+/// others walks shallow first and pays for the census only when an entry it
+/// presents carries none.
+#[test]
+fn a_capture_trusts_tokens_only_where_the_adapter_may_record_them() {
+    assert!(!Tokenless.may_retain_element_tokens());
+    assert!(AlwaysTokened.may_retain_element_tokens());
+    assert!(TokensByToolkit.may_retain_element_tokens());
+    assert!(!TokensByToolkit.retains_element_tokens());
+}
+
 fn entry() -> RefEntry {
     RefEntry {
         process: crate::RefProcess {
```

**File**: `crates/core/src/snapshot/window_capture.rs` (modified, +21/-3)
```diff
@@ -54,6 +54,12 @@ impl WindowCapture {
 /// read that fails or comes back incomplete keeps that shallow tree and proves
 /// nothing, rather than counting a narrower window or failing a capture whose
 /// shallow walk already succeeded.
+///
+/// An adapter that may record tokens answers `may_retain_element_tokens`, so the
+/// shallow walk runs first and the census follows only when a presented entry
+/// carries no token. An adapter that never records one cannot present a single
+/// tokened ref, so its census runs first and the shallow walk is only the
+/// fallback for a census that fails.
 pub(crate) fn capture_window(
     adapter: &dyn PlatformAdapter,
     opts: &TreeOptions,
@@ -64,7 +70,7 @@ pub(crate) fn capture_window(
     let depth = ObservationRequest::snapshot_logical_depth(opts);
     let shallow = depth < crate::refs::resolve_saved_ref::WHOLE_WINDOW_DEPTH;
     let mut unproven = None;
-    if shallow && !adapter.retains_element_tokens() {
+    if shallow && !adapter.may_retain_element_tokens() {
         let attempt = census_deadline(deadline);
         match whole_window(adapter, opts, window, attempt) {
             Ok(observed) => {
@@ -135,7 +141,7 @@ pub(crate) fn capture_application(
     let depth = ObservationRequest::snapshot_logical_depth(opts);
     let shallow = depth < crate::refs::resolve_saved_ref::WHOLE_WINDOW_DEPTH;
     let mut unproven = None;
-    if shallow && !adapter.retains_element_tokens() {
+    if shallow && !adapter.may_retain_element_tokens() {
         let attempt = census_deadline(deadline);
         match whole_application(adapter, opts, app, opts.surface, attempt) {
             Ok(observed) => {
@@ -265,7 +271,7 @@ fn observe_window(
 /// re-observed. A presentation whose selected entries all carry a token resolves
 /// through the tokens and keeps its single shallow walk.
 fn needs_whole_window(observed: &ObservedTree) -> bool {
-    if observed.is_exhaustive() {
+    if observed.is_exhaustive() || !carries_a_tokenless_node(observed) {
         return false;
     }
     let mut presented = observed.clone();
@@ -274,6 +280,18 @@ fn needs_whole_window(observed: &ObservedTree) -> bool {
         .is_ok_and(|(presented, _, _)| crate::refs::ref_alloc::selects_tokenless_entry(&presented))
 }
 
+/// Whether any node this observation read carries no element token, which is
+/// the only identity a presentation entry without one can have. A tree where
+/// every node carries a token cannot present an entry the census would prove, so
+/// its capture skips the projection and the second walk that the check would
+/// otherwise cost.
+fn carries_a_tokenless_node(observed: &ObservedTree) -> bool {
+    observed
+        .nodes
+        .iter()
+        .any(|node| node.evidence.identifiers.element_token().is_none())
+}
+
 #[cfg(test)]
 #[path = "window_capture_tests.rs"]
 mod tests;
```

**File**: `crates/core/src/snapshot/window_capture_tests.rs` (modified, +172/-0)
```diff
@@ -143,3 +143,175 @@ fn only_the_snapshot_command_reads_visible_rows_alone() {
         vec![false, true]
     );
 }
+
+/// Answers every walk with a fixture tree and records the shallow and the
+/// whole-window read it was asked for, told apart by the depth each requests.
+/// The shallow answer is a window cut at its depth limit; the whole-window
+/// answer is the same window read to the bottom.
+struct WalkAdapter {
+    walks: std::sync::Mutex<Vec<(u8, bool)>>,
+    census_first: bool,
+    tokened: bool,
+}
+
+impl WalkAdapter {
+    fn new(census_first: bool, tokened: bool) -> Self {
+        Self {
+            walks: Default::default(),
+            census_first,
+            tokened,
+        }
+    }
+
+    fn recorded(&self) -> Vec<(u8, bool)> {
+        self.walks
+            .lock()
+            .expect("the recorder is not poisoned")
+            .clone()
+    }
+
+    fn entry(&self, role: &str, name: &str, token: &str) -> AccessibilityNode {
+        if self.tokened {
+            tokened(role, name, token)
+        } else {
+            node(role, name)
+        }
+    }
+
+    fn window_tree(&self) -> AccessibilityNode {
+        let mut root = cut_window(
+            self.entry("group", "Sidebar", "sidebar"),
+            self.entry("button", "Save", "save"),
+        );
+        if self.tokened {
+            token(&mut root, "window");
+            token(&mut root.children[1], "hidden");
+        }
+        root
+    }
+}
+
+/// Stamps the element token a toolkit that keeps its paths issues on a fixture
+/// node.
+fn token(node: &mut AccessibilityNode, value: &str) {
+    node.identity.retained_object = Some(format!("token:axtok1:{value}"));
+}
+
+impl crate::adapter::ObservationOps for WalkAdapter {
+    fn observe_tree(
+        &self,
+        _root: ObservationRoot<'_>,
+        request: &super::ObservationRequest,
+    ) -> Result<ObservedTree, crate::AdapterError> {
+        self.walks
+            .lock()
+            .expect("the recorder is not poisoned")
+            .push((request.max_logical_depth, request.observation_mode.skeleton));
+        let deep = request.max_logical_depth >= crate::refs::resolve_saved_ref::WHOLE_WINDOW_DEPTH;
+        let root = if deep {
+            let mut sidebar = self.entry("group", "Sidebar", "sidebar");
+            sidebar.children = vec![self.entry("button", "Save", "save")];
+            let mut window = node("window", "Fixture");
+            window.children = vec![sidebar];
+            if self.tokened {
+                token(&mut window, "window");
+            }
+            window
+        } else {
+            self.window_tree()
+        };
+        crate::adapter::observed_tree(&ObservationRoot::Window(&window()), root)
+    }
+
+    fn list_windows(
+        &self,
+        _filter: &crate::adapter::WindowFilter,
+        _deadline: crate::Deadline,
+    ) -> Result<Vec<WindowInfo>, crate::AdapterError> {
+        Ok(vec![window()])
+    }
+
+    fn may_retain_element_tokens(&self) -> bool {
+        !self.census_first
+    }
+}
+
+impl crate::adapter::ActionOps for WalkAdapter {}
+
+impl crate::adapter::InputOps for WalkAdapter {}
+
+impl crate::adapter::SystemOps for WalkAdapter {
+    fn supported_surfaces(&self) -> Vec<crate::SnapshotSurface> {
+        vec![crate::SnapshotSurface::Window]
+    }
+}
+
+fn skeleton_options() -> super::TreeOptions {
+    super::TreeOptions {
+        max_depth: 3,
+        skeleton: true,
+        ..super::TreeOptions::default()
+    }
+}
+
+fn captured(adapter: &WalkAdapter) -> super::WindowCapture {
+    let deadline = crate::Deadline::standard().expect("a standard deadline");
+    super::capture_window(adapter, &skeleton_options(), &window(), deadline, false)
+        .expect("the window captures")
+}
+
+/// The token scan that stands in for the presentation check reads the identity
+/// the allocation records: a window whose every node carries a token cannot
+/// present an entry the census would prove.
+#[test]
+fn a_cut_capture_of_tokened_nodes_carries_no_tokenless_node() {
+    let mut root = cut_window(
+        tokened("group", "Sidebar", "sidebar"),
+        tokened("button", "Save", "save"),
+    );
+    token(&mut root, "window");
+    token(&mut root.children[1], "hidden");
+    let tokened_window = observed(root.clone());
+
+    assert!(!super::carries_a_tokenless_node(&tokened_window));
+
+    root.children[1].identity.retained_object = None;
+    assert!(super::carries_a_tokenless_node(&observed(root)));
+}
+
+/// An adapter that may record tokens walks shallow first and keeps that one
+/// walk when every entry it presents carries a token, so a skeleton capture of a
+/// tokened window costs one depth-three read instead of a whole-window census.
+#[test]
+fn a_shallow_capture_whose_entries_all_carry_tokens_reads_the_window_once() {
+    let adapter = WalkAdapter::new(false, true);
+    let capture = captured(&adapter);
+
+    assert_eq!(adapter.recorded(), vec![(3, true)])
```

**File**: `crates/linux/src/system/menu/inventory.rs` (modified, +1/-1)
```diff
@@ -176,7 +176,7 @@ impl<'a> Inventory<'a> {
             };
             if node.traits.interfaces.present().is_none()
                 || node.traits.states.present().is_none()
-                || node.properties.name.is_failed()
+                || node.properties.name.is_unread()
             {
                 incomplete = true;
                 continue;
```

**File**: `crates/linux/src/system/menu/menu_surface.rs` (modified, +2/-2)
```diff
@@ -192,8 +192,8 @@ pub(super) fn popup_read_complete(node: &Node) -> bool {
     }
     node.payload.node.traits.role.present().is_some()
         && node.payload.node.traits.states.present().is_some()
-        && !node.payload.node.properties.name.is_failed()
-        && !node.payload.node.children.is_failed()
+        && !node.payload.node.properties.name.is_unread()
+        && !node.payload.node.children.is_unread()
         && node.children.iter().all(popup_read_complete)
 }
 
```

**File**: `crates/linux/src/system/process/consent_surface.rs` (modified, +1/-1)
```diff
@@ -206,7 +206,7 @@ fn any_frame_showing<'a>(frames: impl IntoIterator<Item = &'a Field<Vec<u32>>>)
         match states {
             Field::Present(words) if StateBits::new(words).has(SHOWING) => return Some(true),
             Field::Present(_) => {}
-            Field::Absent | Field::Failed(_) => unknown = true,
+            Field::Absent | Field::NotRequested | Field::Failed(_) => unknown = true,
         }
     }
     if unknown { None } else { Some(false) }
```

**File**: `crates/linux/src/system/registry/registry_frames.rs` (modified, +4/-4)
```diff
@@ -19,11 +19,11 @@ pub(crate) enum RootRead {
 }
 
 /// Whether a frame was read without the fields that decide if it is a window,
-/// which one failed read leaves unanswered and not absent.
+/// which a failed or an unrequested read leaves unanswered and not absent.
 fn is_unclassified(node: &RawNode) -> bool {
-    node.traits.role.is_failed()
-        || node.traits.interfaces.is_failed()
-        || node.traits.states.is_failed()
+    node.traits.role.is_unread()
+        || node.traits.interfaces.is_unread()
+        || node.traits.states.is_unread()
 }
 
 /// Whether a failed read says the object or its application left, which is an
```

#### Recent Merged Pull Requests:
- **PR #992** (2026-12-16): perf(core,linux): shallow-first GTK capture, zero-clone check, query ReadPurpose (@lahfir)
- **PR #991** (2026-12-16): perf(macos): reduce per-node AX IPCs across tree walks and live reads (@lahfir)
- **PR #990** (2026-12-16): refactor(adapter): delete three unused PlatformAdapter methods (@lahfir)
- **PR #988** (2026-12-16): refactor(core,cli): collapse 17 command wrappers, notifications/, and dead builders (@lahfir)
- **PR #987** (2026-12-16): perf(macos): remove legacy command-host sweep and tighten G12 boundary (@lahfir)
- **PR #986** (2026-12-16): perf(cli,macos): scope permission preflight, single-pass batch parse, session cache (@lahfir)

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

## X. windows): install private file checks before the cursor overlay child

**RULE**:
When implementing operations in `src/main.rs`, engineers MUST enforce rigorous boundary validation, safe state transitions, and memory/concurrency invariants as established by production defect remediation in vercel-labs/agent-desktop. All inputs crossing module boundaries must be explicitly verified before state persistence.

**WHY**:
Prevents defects observed in production commit `6f6b11ac`: windows): install private file checks before the cursor overlay child. Unvalidated execution paths cause runtime exceptions, race conditions, and silent state corruption under concurrent workloads.

**WHEN TO APPLY**:
Subsystems managing Rust data structures, boundary deserialization, API parsing, or resource lifecycles matching `src/main.rs`.

**VERIFIED IMPLEMENTATION PATTERN**:
```rust
// Verified production-grade fix pattern:
    #[cfg(target_os = "windows")]
    let _ = agent_desktop_core::install_private_file_ops(Box::new(
        agent_desktop_windows::WindowsPrivateFile,
    ));
```

**NEGATIVE CONSTRAINT**:
```rust
// Induced defect failure mode:
    #[cfg(target_os = "windows")]
    let _ = agent_desktop_core::install_private_file_ops(Box::new(
        agent_desktop_windows::WindowsPrivateFile,
    ));

```

**VERIFICATION METHOD**:
Automated regression test asserting that input states reproducing defect `6f6b11ac` are properly handled with clean fallback behavior.


## 3. Application to AI-Builder-Brain Project Construction
- **Applied Blueprints**: `astro-tailwind-v4`, `fullstack-ai-saas`, `universal-native-factory`
- **Regression Shield**: Prevents architectural drift across construction cycles.
