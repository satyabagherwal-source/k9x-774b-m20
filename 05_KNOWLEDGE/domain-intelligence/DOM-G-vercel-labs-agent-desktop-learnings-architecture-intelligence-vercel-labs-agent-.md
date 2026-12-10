# Domain G — Architecture Intelligence: Architecture Intelligence: vercel-labs-agent-desktop-learnings Core Invariants

<!-- PROVENANCE_START
{
  "source_repository": "vercel-labs-agent-desktop-learnings",
  "source_url": "unknown",
  "source_version": "HEAD",
  "license": "Open-Source",
  "timestamp": "2026-12-10T09:54:57.356Z",
  "ai_provider": "universal-multi-artifact-distributor",
  "generator_version": "2.0.0-universal",
  "learning_id": "LEARN-EVO-vercel-labs-agent-desktop-learnings",
  "canonical_classification": "domain_intelligence"
}
PROVENANCE_END -->
> **Provenance**: Harvested from [vercel-labs-agent-desktop-learnings](unknown) (Revision: `HEAD`).  
> **License**: Open-Source | **Timestamp**: `2026-12-10T09:54:57.356Z`  
> **Learning ID**: `LEARN-EVO-vercel-labs-agent-desktop-learnings`


## 1. Domain Taxonomy & Context
- **Canonical Domain**: Domain G (Architecture Intelligence)
- **Secondary Corroborating Domains**: K (Quality & Verification Intelligence), D (Research & Knowledge Intelligence), H (Technical Construction Intelligence), A (Human & Need Intelligence), M (Feedback & Evolution Intelligence), I (Content & Information Intelligence), J (Search & Distribution Intelligence), B (Product Intelligence), L (Deployment & Operations Intelligence)
- **Confidence Rating**: 50%

## 2. Core Domain Invariants & Discovered Laws
The following architectural invariants have been empirically discovered and recorded from vercel-labs-agent-desktop-learnings:

> **Canonical Learning Artifact**: `07_PROJECT_LEARNING/vercel-labs-agent-desktop-learnings.md`  
> **Source**: github ([https://github.com/vercel-labs/agent-desktop](https://github.com/vercel-labs/agent-desktop))  
> **Source Version**: `2740d38a`  
> **License**: Apache-2.0  
> **Synthesized By**: zero-clone-structural-synthesizer  
> **Timestamp**: 2026-12-10T09:54:42.916Z  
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
> **Harvest Timestamp**: 2026-12-10T09:54:42.911Z  
> **Compliance State**: Free Tier Guaranteed | Strict Rate-Limit Backoff Honored  

---

## 1. Context & Architectural Overview
- **Repository / Resource**: `vercel-labs/agent-desktop`
- **Description**: Computer use CLI for AI agents
- **Primary Language / Ecosystem**: Rust
- **Discovered Manifests / Configurations**: Cargo.toml, README.md
- **Stars / Engagement**: 28704 stars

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

### Incident Patch 1: `ae1b9af0` (2026-12-10)
**Commit Message**: fix(notifications): keep post-delivery retry semantics when cleanup fails (#882)

**File**: `crates/core/src/actions/delivery_semantics.rs` (modified, +67/-1)
```diff
@@ -1,6 +1,12 @@
 use serde::{Deserialize, Deserializer, Serialize, Serializer, ser::SerializeStruct};
 
-use crate::{DeliveryDisposition, RetryDisposition};
+use crate::{AdapterError, DeliveryDisposition, RetryDisposition};
+
+/// Guidance for a teardown failure that followed a completed operation: name
+/// the state to inspect, never the mutation to re-run.
+const CLEANUP_AFTER_DELIVERY: &str = "The operation already ran, but cleaning up its session \
+                                      failed. Inspect the current desktop state before taking \
+                                      further action.";
 
 #[derive(Debug, Clone, Copy, Default, PartialEq, Eq)]
 pub enum DeliverySemantics {
@@ -33,6 +39,27 @@ impl DeliverySemantics {
         Self::DeliveredVerified
     }
 
+    /// The monotonic delivery lattice: `NotDelivered`, `DeliveryUncertain`,
+    /// `DeliveredUnverified`, then `DeliveredVerified`. `Unknown` rises to any
+    /// known floor, and an already stronger disposition is never lowered.
+    pub const fn at_least(self, floor: Self) -> Self {
+        if floor.rank() > self.rank() {
+            floor
+        } else {
+            self
+        }
+    }
+
+    const fn rank(self) -> u8 {
+        match self {
+            Self::Unknown => 0,
+            Self::NotDelivered => 1,
+            Self::DeliveryUncertain => 2,
+            Self::DeliveredUnverified => 3,
+            Self::DeliveredVerified => 4,
+        }
+    }
+
     /// Folds the per-entry outcomes of one batch command into a single
     /// disposition. A failure whose dispatch may have started makes the whole
     /// batch delivered-unverified; verified dismissals beside only
@@ -52,6 +79,45 @@ impl DeliverySemantics {
         Self::delivered_verified()
     }
 
+    /// Merges a session's result with the outcome of tearing that session down.
+    ///
+    /// Teardown runs after the wrapped call finished, so its failure is
+    /// reported without erasing what the call accomplished: the returned error
+    /// carries at least the floor `delivered_floor` derives from the completed
+    /// value, and a consumer is never invited to retry work that already
+    /// reached the application. When the completed work is no longer safe to
+    /// re-run, the teardown error's own suggestion is replaced as well: it
+    /// describes the step that failed, not the mutation that already ran. A
+    /// failed call keeps its own error, because its disposition already
+    /// describes what that failure delivered.
+    pub fn merge_session_cleanup<T>(
+        result: Result<T, AdapterError>,
+        cleanup: Result<(), AdapterError>,
+        delivered_floor: impl FnOnce(&T) -> Self,
+    ) -> Result<T, AdapterError> {
+        match (result, cleanup) {
+            (Ok(value), Ok(())) => Ok(value),
+            (Ok(value), Err(close_err)) => {
+                let disposition = close_err.disposition.at_least(delivered_floor(&value));
+                let error = close_err.with_disposition(disposition);
+                let error = if disposition.retry() == RetryDisposition::Unsafe {
+                    error.with_suggestion(CLEANUP_AFTER_DELIVERY)
+                } else {
+                    error
+                };
+                Err(error)
+            }
+            (Err(err), Ok(())) => Err(err),
+            (Err(err), Err(close_err)) => {
+                tracing::warn!(
+                    error = %close_err,
+                    "session cleanup also failed after the operation failed"
+                );
+                Err(err)
+            }
+        }
+    }
+
     pub const fn delivery(self) -> DeliveryDisposition {
         match self {
             Self::Unknown => DeliveryDisposition::Unknown,
```

**File**: `crates/core/src/actions/delivery_semantics_tests.rs` (modified, +146/-0)
```diff
@@ -1,4 +1,11 @@
 use super::*;
+use crate::{AdapterError, AppError, ErrorCode, ErrorPayload, RetryDisposition};
+
+fn focus_restoration_failure() -> AdapterError {
+    AdapterError::timeout("Could not restore focus through accessibility")
+        .with_suggestion("Refresh the target and retry")
+        .with_disposition(DeliverySemantics::not_delivered())
+}
 
 #[test]
 fn canonical_json_roundtrips() {
@@ -96,3 +103,142 @@ fn merged_reports_verified_for_partial_batch_with_unsent_failures() {
         "a re-run captures a fresh listing and can dismiss new arrivals"
     );
 }
+
+#[test]
+fn at_least_orders_the_whole_lattice_and_never_lowers_a_disposition() {
+    let lattice = [
+        DeliverySemantics::unknown(),
+        DeliverySemantics::not_delivered(),
+        DeliverySemantics::uncertain(),
+        DeliverySemantics::delivered_unverified(),
+        DeliverySemantics::delivered_verified(),
+    ];
+
+    for (position, disposition) in lattice.iter().enumerate() {
+        for (floor_position, floor) in lattice.iter().enumerate() {
+            assert_eq!(
+                disposition.at_least(*floor),
+                lattice[position.max(floor_position)],
+                "{disposition:?} raised to {floor:?}"
+            );
+        }
+    }
+}
+
+#[test]
+fn a_completed_mutation_stays_unsafe_to_retry_when_cleanup_fails() {
+    let error = DeliverySemantics::merge_session_cleanup(
+        Ok::<_, AdapterError>("dismissed"),
+        Err(focus_restoration_failure()),
+        |_| DeliverySemantics::delivered_verified(),
+    )
+    .expect_err("the cleanup failure is still reported");
+
+    assert_eq!(error.code, ErrorCode::Timeout);
+    assert_eq!(error.disposition, DeliverySemantics::delivered_verified());
+
+    let payload = ErrorPayload::from_app_error(&AppError::Adapter(error));
+    assert_eq!(payload.disposition.retry(), RetryDisposition::Unsafe);
+    assert!(
+        payload.recovery.is_none(),
+        "a completed mutation must not advertise a safe retry"
+    );
+    let suggestion = payload.suggestion.as_deref().unwrap_or_default();
+    assert!(
+        !suggestion.to_lowercase().contains("retry"),
+        "the teardown suggestion must not offer a retry: {suggestion}"
+    );
+    assert!(
+        suggestion.contains("Inspect the current desktop state"),
+        "the teardown suggestion must name what to inspect: {suggestion}"
+    );
+}
+
+#[test]
+fn a_completed_read_stays_safe_to_retry_when_cleanup_fails() {
+    let error = DeliverySemantics::merge_session_cleanup(
+        Ok::<_, AdapterError>(vec!["notification"]),
+        Err(focus_restoration_failure()),
+        |_| DeliverySemantics::not_delivered(),
+    )
+    .expect_err("the cleanup failure is still reported");
+
+    assert_eq!(error.disposition, DeliverySemantics::not_delivered());
+    assert_eq!(error.disposition.retry(), RetryDisposition::Safe);
+    assert_eq!(
+        error.suggestion.as_deref(),
+        Some("Refresh the target and retry"),
+        "a retry-safe read keeps its own teardown advice"
+    );
+}
+
+#[test]
+fn the_floor_rises_from_the_completed_value_and_never_lowers_cleanup_evidence() {
+    let error = DeliverySemantics::merge_session_cleanup(
+        Ok::<_, AdapterError>((0_usize, 2_usize)),
+        Err(focus_restoration_failure()),
+        |(dismissed, failures)| {
+            if *failures > 0 {
+                DeliverySemantics::delivered_unverified()
+            } else if *dismissed > 0 {
+                DeliverySemantics::delivered_verified()
+            } else {
+                DeliverySemantics::not_delivered()
+            }
+        },
+    )
+    .expect_err("the cleanup failure is still reported");
+
+    assert_eq!(error.disposition, DeliverySemantics::delivered_unverified());
+
+    let already_stronger =
+        DeliverySemantics::merge_session_cleanup(
+            Ok::<_, AdapterError>("listed"),
+            Err(focus_restoration_failure()
+                .with_disposition(DeliverySemantics::delivered_unverified())),
+            |_| DeliverySemantics::not_delivered(),
+        )
+        .expect_err("the cleanup failure is still reported");
+
+    assert_eq!(
+        already_stronger.disposition,
+        DeliverySemantics::delivered_unverified()
+    );
+    assert!(
+        !already_stronger
+            .suggestion
+            .as_deref()
+            .unwrap_or_default()
+            .to_lowercase()
+            .contains("retry"),
+        "cleanup evidence that is already retry-unsafe also loses its retry advice"
+    );
+}
+
+#[test]
+fn merge_session_cleanup_reports_the_operations_own_error_unchanged() {
+    let operation = AdapterError::new(ErrorCode::ElementNotFound, "operation failed");
+    let cleanup = focus_restoration_failure();
+
+    let with_clean_shutdown =
+        DeliverySemantics::merge_session_cleanup::<()>(Err(operation), Ok(()), |_| {
+            DeliverySemantics::delivered_verified()
+        })
+        .expect_e
```

**File**: `crates/macos/src/notifications/actions.rs` (modified, +11/-5)
```diff
@@ -1,6 +1,6 @@
 use agent_desktop_core::{
-    ActionResult, AdapterError, Deadline, ErrorCode, InteractionPolicy, NotificationFilter,
-    NotificationIdentity, NotificationInfo, verify_notification_identity,
+    ActionResult, AdapterError, Deadline, DeliverySemantics, ErrorCode, InteractionPolicy,
+    NotificationFilter, NotificationIdentity, NotificationInfo, verify_notification_identity,
 };
 
 use crate::actions::DeliveryTracker;
@@ -21,7 +21,7 @@ pub fn dismiss_notification(
     require_foreground_policy(policy)?;
     let session = NcSession::open(policy, deadline)?;
     let result = dismiss_impl(index, app_filter, identity, policy, session.pid(), deadline);
-    close_session(session, result)
+    close_session(session, result, |_| DeliverySemantics::delivered_verified())
 }
 
 pub fn dismiss_all(
@@ -32,7 +32,11 @@ pub fn dismiss_all(
     require_foreground_policy(policy)?;
     let session = NcSession::open(policy, deadline)?;
     let result = dismiss_all_impl(app_filter, policy, session.pid(), deadline);
-    close_session(session, result)
+    close_session(session, result, |(dismissed, failures)| {
+        let floors: Vec<DeliverySemantics> =
+            failures.iter().map(|failure| failure.disposition).collect();
+        DeliverySemantics::merged(dismissed.len(), &floors)
+    })
 }
 
 pub fn notification_action(
@@ -45,7 +49,9 @@ pub fn notification_action(
     require_foreground_policy(policy)?;
     let session = NcSession::open(policy, deadline)?;
     let result = action_impl(index, identity, action_name, session.pid(), deadline);
-    close_session(session, result)
+    close_session(session, result, |result: &ActionResult| {
+        result.disposition()
+    })
 }
 
 #[cfg(target_os = "macos")]
```

**File**: `crates/macos/src/notifications/list.rs` (modified, +3/-2)
```diff
@@ -1,5 +1,6 @@
 use agent_desktop_core::{
-    AdapterError, Deadline, InteractionPolicy, NotificationFilter, NotificationInfo,
+    AdapterError, Deadline, DeliverySemantics, InteractionPolicy, NotificationFilter,
+    NotificationInfo,
 };
 
 use super::nc_session::{NcSession, close_session};
@@ -11,7 +12,7 @@ pub fn list_notifications(
 ) -> Result<Vec<NotificationInfo>, AdapterError> {
     let session = NcSession::open(policy, deadline)?;
     let result = list_from_nc(filter, session.pid(), deadline);
-    close_session(session, result)
+    close_session(session, result, |_| DeliverySemantics::not_delivered())
 }
 
 #[cfg(target_os = "macos")]
```

**File**: `crates/macos/src/notifications/nc_session.rs` (modified, +8/-18)
```diff
@@ -1,27 +1,15 @@
-use agent_desktop_core::{AdapterError, Deadline, InteractionPolicy, KeyCombo, ProcessIdentity};
+use agent_desktop_core::{
+    AdapterError, Deadline, DeliverySemantics, InteractionPolicy, KeyCombo, ProcessIdentity,
+};
 
 const CLEANUP_TIMEOUT_MS: u64 = 2_000;
 
 pub(crate) fn close_session<T>(
     session: NcSession,
     result: Result<T, AdapterError>,
+    delivered_floor: impl FnOnce(&T) -> DeliverySemantics,
 ) -> Result<T, AdapterError> {
-    merge_session_result(result, session.close())
-}
-
-fn merge_session_result<T>(
-    result: Result<T, AdapterError>,
-    cleanup: Result<(), AdapterError>,
-) -> Result<T, AdapterError> {
-    match (result, cleanup) {
-        (Ok(value), Ok(())) => Ok(value),
-        (Ok(_), Err(close_err)) => Err(close_err),
-        (Err(err), Ok(())) => Err(err),
-        (Err(err), Err(close_err)) => {
-            tracing::warn!(error = %close_err, "notification center cleanup also failed after the operation failed");
-            Err(err)
-        }
-    }
+    DeliverySemantics::merge_session_cleanup(result, session.close(), delivered_floor)
 }
 
 pub(crate) struct NcSession {
@@ -100,7 +88,9 @@ impl NcSession {
             }
             Err(error) => {
                 let cleanup = session.cleanup_with(ops.close, ops.reactivate);
-                merge_session_result(Err(error), cleanup)
+                DeliverySemantics::merge_session_cleanup(Err(error), cleanup, |_: &Self| {
+                    DeliverySemantics::unknown()
+                })
             }
         }
     }
```

**File**: `crates/macos/src/notifications/nc_session_tests.rs` (modified, +69/-12)
```diff
@@ -1,5 +1,8 @@
-use super::{NcSession, NcSessionOps, merge_session_result};
-use agent_desktop_core::{AdapterError, Deadline, ErrorCode, ProcessIdentity};
+use super::{NcSession, NcSessionOps};
+use agent_desktop_core::{
+    AdapterError, AppError, Deadline, DeliveryDisposition, DeliverySemantics, ErrorCode,
+    ErrorPayload, NotificationInfo, ProcessIdentity, RetryDisposition,
+};
 
 #[test]
 fn closed_notification_center_is_policy_denied_headlessly() {
@@ -64,22 +67,76 @@ fn cleanup_retries_only_the_failed_step_with_a_fresh_budget() {
 }
 
 #[test]
-fn operation_failure_wins_when_cleanup_also_fails() {
-    let operation = AdapterError::new(ErrorCode::ElementNotFound, "operation failed");
-    let cleanup = AdapterError::timeout("cleanup failed");
+fn a_completed_dismissal_stays_retry_unsafe_when_focus_restoration_fails() {
+    let mut session = NcSession {
+        pid: 7,
+        close_pending: false,
+        previous_app: Some(ProcessIdentity::new(9_u32, "instance")),
+        cleanup_on_drop: false,
+    };
+    let restore_attempts = std::cell::Cell::new(0);
 
-    let error = merge_session_result::<()>(Err(operation), Err(cleanup)).unwrap_err();
+    let cleanup = session
+        .close_with(
+            |_| Ok(()),
+            |_, _| {
+                restore_attempts.set(restore_attempts.get() + 1);
+                Err(crate::system::focus::map_ax_read_error(
+                    accessibility_sys::kAXErrorCannotComplete,
+                    "restore focus to the previous app",
+                ))
+            },
+        )
+        .expect_err("focus restoration fails twice");
 
-    assert_eq!(error.code, ErrorCode::ElementNotFound);
-}
+    assert_eq!(
+        cleanup.suggestion.as_deref(),
+        Some("Refresh the target and retry"),
+        "the teardown failure carries the real focus-restoration advice"
+    );
 
-#[test]
-fn cleanup_failure_replaces_an_apparent_operation_success() {
-    let cleanup = AdapterError::timeout("cleanup failed");
+    assert_eq!(
+        restore_attempts.get(),
+        2,
+        "close_with retries the failed cleanup step once"
+    );
 
-    let error = merge_session_result(Ok("value"), Err(cleanup)).unwrap_err();
+    let dismissed = NotificationInfo {
+        index: 1,
+        app_name: "Mail".into(),
+        title: "Hello".into(),
+        body: None,
+        actions: Vec::new(),
+    };
+    let error = DeliverySemantics::merge_session_cleanup(
+        Ok::<_, AdapterError>(dismissed),
+        Err(cleanup),
+        |_| DeliverySemantics::delivered_verified(),
+    )
+    .expect_err("the teardown failure is still reported");
 
     assert_eq!(error.code, ErrorCode::Timeout);
+    assert_eq!(error.disposition.retry(), RetryDisposition::Unsafe);
+
+    let payload = ErrorPayload::from_app_error(&AppError::Adapter(error));
+    assert_eq!(
+        payload.disposition.delivery(),
+        DeliveryDisposition::DeliveredVerified
+    );
+    assert_eq!(payload.disposition.retry(), RetryDisposition::Unsafe);
+    assert!(
+        payload.recovery.is_none(),
+        "a completed dismissal must not advertise a safe retry"
+    );
+    let suggestion = payload.suggestion.as_deref().unwrap_or_default();
+    assert!(
+        !suggestion.to_lowercase().contains("retry"),
+        "the teardown suggestion must not offer a retry: {suggestion}"
+    );
+    assert!(
+        suggestion.contains("Inspect the current desktop state"),
+        "the teardown suggestion must name what to inspect: {suggestion}"
+    );
 }
 
 #[test]
```

**File**: `crates/windows/src/notifications/actions.rs` (modified, +9/-3)
```diff
@@ -35,7 +35,7 @@ pub fn dismiss_notification(
     require_foreground_policy(policy)?;
     let session = ActionCenterSession::open(policy, deadline)?;
     let result = dismiss_impl(index, app_filter, identity, session.hwnd(), deadline);
-    close_session(session, result)
+    close_session(session, result, |_| DeliverySemantics::delivered_verified())
 }
 
 /// Clears the center and reports the outcome against the identity set captured
@@ -54,7 +54,11 @@ pub fn dismiss_all(
     require_foreground_policy(policy)?;
     let session = ActionCenterSession::open(policy, deadline)?;
     let result = super::dismiss_all::dismiss_all_impl(app_filter, session.hwnd(), deadline);
-    close_session(session, result)
+    close_session(session, result, |(dismissed, failures)| {
+        let floors: Vec<DeliverySemantics> =
+            failures.iter().map(|failure| failure.disposition).collect();
+        DeliverySemantics::merged(dismissed.len(), &floors)
+    })
 }
 
 /// Invokes the named action button on the identified notification.
@@ -73,7 +77,9 @@ pub fn notification_action(
     require_foreground_policy(policy)?;
     let session = ActionCenterSession::open(policy, deadline)?;
     let result = action_impl(index, identity, action_name, session.hwnd(), deadline);
-    close_session(session, result)
+    close_session(session, result, |result: &ActionResult| {
+        result.disposition()
+    })
 }
 
 /// Removes the entry at `index` with its own dismiss control, then verifies.
```

**File**: `crates/windows/src/notifications/list.rs` (modified, +3/-2)
```diff
@@ -1,5 +1,6 @@
 use agent_desktop_core::{
-    AdapterError, Deadline, InteractionPolicy, NotificationFilter, NotificationInfo,
+    AdapterError, Deadline, DeliverySemantics, InteractionPolicy, NotificationFilter,
+    NotificationInfo,
 };
 
 use super::read::ListEntry;
@@ -24,7 +25,7 @@ pub(crate) fn list_notifications(
 ) -> Result<Vec<NotificationInfo>, AdapterError> {
     let session = ActionCenterSession::open(policy, deadline)?;
     let result = list_from_center(filter, session.hwnd(), deadline);
-    close_session(session, result)
+    close_session(session, result, |_| DeliverySemantics::not_delivered())
 }
 
 fn list_from_center(
```

---

### Incident Patch 2: `d55f40dc` (2026-12-10)
**Commit Message**: fix(e2e-linux): validate session base ancestry and open display lock safely (#879)

**File**: `tests/e2e-linux/README.md` (modified, +8/-6)
```diff
@@ -12,7 +12,7 @@ bash tests/e2e-linux/run.sh --tier x11-openbox
 
 Each run builds (`cargo build --locked --release`) into its own suite's temporary Cargo target, stages both executables in `<suite>/bin/`, and records their SHA256s in adjacent `.sha256` files and in the startup `image:` lines. It then removes the build intermediates. Every leg uses that pinned pair. A staged hash mismatch fails the run, and other worktrees' builds cannot replace either image. An externally supplied `AGENT_DESKTOP_E2E_BIN` (or `AGENT_DESKTOP_E2E_BIN_SRC`) skips the build and freezes that image and its adjacent helper before the interaction lease is taken.
 
-Omit `--tier` to run all tiers sequentially. Set `AGENT_DESKTOP_E2E_SUITE` to a fresh directory to choose the evidence location. The default is a fresh directory under `$AGENT_DESKTOP_SESSION_BASE` when nonempty, otherwise `$XDG_RUNTIME_DIR/agent-desktop-sessions` when `XDG_RUNTIME_DIR` is nonempty, otherwise `/tmp/agent-desktop-sessions-<uid>` with the numeric user ID. The base is created with mode 0700. The runner starts its own private sessions and takes the interaction lease.
+Omit `--tier` to run all tiers sequentially. Set `AGENT_DESKTOP_E2E_SUITE` to a fresh directory to choose the evidence location. The default is a fresh directory under `$AGENT_DESKTOP_SESSION_BASE` when nonempty, otherwise `$XDG_RUNTIME_DIR/agent-desktop-sessions` when `XDG_RUNTIME_DIR` is nonempty, otherwise `/tmp/agent-desktop-sessions-<uid>` with the numeric user ID. The base is created with mode 0700 and must be a directory the calling user owns. A base that is a symlink, a non-directory, owned by another user, or that contains a `..` segment is refused, and so is one that is group- or world-writable; an owned base with no group or world write bit, such as 0755, is restricted to 0700. Every directory above the base must be owned by the calling user or by root and free of group and world write permission, except for a root-owned sticky directory such as `/tmp`. The `display.lock` the session wrappers take is opened without truncation and without following links, in the base directory the wrapper just validated. The runner starts its own private sessions and takes the interaction lease.
 
 Exit codes: `0` every leg passed or asserted its refusal; `1` any other outcome (see Outcomes); `2` the gate refused to start (missing prerequisite, unknown leg, leg not registered for the tier, staging failure, or the interaction lease is already held). Nothing ran on exit 2.
 
@@ -155,18 +155,20 @@ At startup the runner prints `suite:` and both `image:` hashes. When a private t
 This bounded check waits for the receipt rather than guessing a PID or sleeping before a signal:
 
 ```sh
+set -euo pipefail
 export CARGO_INCREMENTAL=0
-base=${AGENT_DESKTOP_SESSION_BASE:-${XDG_RUNTIME_DIR:+$XDG_RUNTIME_DIR/agent-desktop-sessions}}
-base=${base:-/tmp/agent-desktop-sessions-$(id -u)}
 umask 077
-mkdir -p "$base"
-suite=$(mktemp -d "$base/e2e-cancel.XXXXXX")
+. tests/e2e-linux/session/session-base.sh
+base=$(ad_session_base)
+ad_session_ensure_base "$base" || exit 1
+suite=$(mktemp -d "$AGENT_DESKTOP_SESSION_BASE/e2e-cancel.XXXXXX")
 AGENT_DESKTOP_E2E_SUITE="$suite" bash tests/e2e-linux/run.sh \
   --tier x11-mutter --leg ref_actions.right_click >"$suite/run.log" 2>&1 &
 job=$!
 python3 -I tests/e2e-linux/runner/cancel.py "$suite/x11-mutter.ready.json" --wait 600
 signal_rc=$?
-wait "$job"; rc=$?
+rc=0
+wait "$job" || rc=$?
 cat "$suite/run.log"
 test "$signal_rc" -eq 0 && test "$rc" -eq 143 || exit 1
 python3 -I tests/e2e-linux/runner/cancel.py "$suite/x11-mutter.ready.json" \
```

**File**: `tests/e2e-linux/live_gate.py` (modified, +6/-6)
```diff
@@ -23,6 +23,7 @@
     BARE_CASES, CLI_WAYLAND, CURSOR_WAYLAND, EXTERNAL_WAYLAND, HELPER_PARENTS,
     MUTTER_MODULES, OPENBOX_CASES, PARALLEL_READS, TIERS, WAYLAND_MODULES,
 )
+from runner import session_base
 
 RESULT = re.compile(r"^(ok|failed|ignored) (\S+)\s*$", re.MULTILINE)
 ACTIVE = []
@@ -327,13 +328,12 @@ def main():
     if args.timeout <= 0:
         parser.error("--timeout must be positive")
     os.chdir(ROOT)
-    base = Path(
-        os.environ.get("AGENT_DESKTOP_SESSION_BASE")
-        or (Path(os.environ["XDG_RUNTIME_DIR"]) / "agent-desktop-sessions"
-            if os.environ.get("XDG_RUNTIME_DIR") else Path(f"/tmp/agent-desktop-sessions-{os.getuid()}"))
-    )
+    base = session_base.resolve()
     if args.output is None or not (args.merge or args.list):
-        base.mkdir(mode=0o700, parents=True, exist_ok=True)
+        try:
+            base = session_base.verified()
+        except session_base.SessionBaseError as error:
+            raise SystemExit(f"live-gate: {error}") from error
     output = (args.output or base / f"live-gate-{time.time_ns()}").resolve()
     output.mkdir(parents=True, exist_ok=True)
     manifest_path = output / "manifest.json"
```

**File**: `tests/e2e-linux/runner/gate.py` (modified, +4/-9)
```diff
@@ -5,7 +5,7 @@
 import sys
 from pathlib import Path
 
-from runner import session
+from runner import session, session_base
 
 BASE_TOOLS = (
     "Xvfb",
@@ -110,13 +110,8 @@ def check_prerequisites(
     )
     if not Path(binary).is_file():
         missing.append(f"missing release binary: {binary}")
-    session_base = Path(
-        env.get("AGENT_DESKTOP_SESSION_BASE")
-        or (Path(env["XDG_RUNTIME_DIR"]) / "agent-desktop-sessions"
-            if env.get("XDG_RUNTIME_DIR") else Path(f"/tmp/agent-desktop-sessions-{os.getuid()}"))
-    )
     try:
-        session_base.mkdir(mode=0o700, parents=True, exist_ok=True)
-    except OSError as error:
-        missing.append(f"the session base is not writable: {error}")
+        session_base.ensure_private(session_base.resolve(env))
+    except (OSError, session_base.SessionBaseError) as error:
+        missing.append(f"the session base is not usable: {error}")
     return missing
```

**File**: `tests/e2e-linux/runner/main.py` (modified, +7/-7)
```diff
@@ -268,7 +268,7 @@ def _run_tier(tier_name: str, legs_for_tier, impls, suite_dir: Path, verify_bina
 def main(argv: list[str]) -> int:
     args = parse_args(argv)
     import scenarios
-    from runner import gate, legs, report, session, stage, verdict
+    from runner import gate, legs, report, session, session_base, stage, verdict
 
     tiers = (args.tier,) if args.tier else TIER_CHOICES
     selected_ids = ({name.strip() for name in args.leg.split(",")} if args.leg
@@ -315,12 +315,12 @@ def main(argv: list[str]) -> int:
             return report.exit_code(0, True)
     os.environ["AGENT_DESKTOP_E2E_BIN"] = str(binary)
 
-    session_base = Path(
-        env.get("AGENT_DESKTOP_SESSION_BASE")
-        or (Path(env["XDG_RUNTIME_DIR"]) / "agent-desktop-sessions"
-            if env.get("XDG_RUNTIME_DIR") else Path(f"/tmp/agent-desktop-sessions-{os.getuid()}"))
-    )
-    session.sweep_strays(session_base)
+    try:
+        base = session_base.verified(env)
+    except session_base.SessionBaseError as error:
+        print(f"gate: {error}", file=sys.stderr)
+        return report.exit_code(0, True)
+    session.sweep_strays(base)
 
     impls = legs.implementations()
     outcomes = []
```

**File**: `tests/e2e-linux/runner/prepare.py` (modified, +5/-7)
```diff
@@ -9,16 +9,14 @@
 
 HARNESS = Path(__file__).resolve().parent.parent
 sys.path.insert(0, str(HARNESS))
-from runner import stage
+from runner import session_base, stage
 
 
 def main(argv: list[str]) -> None:
-    base = Path(
-        os.environ.get("AGENT_DESKTOP_SESSION_BASE")
-        or (Path(os.environ["XDG_RUNTIME_DIR"]) / "agent-desktop-sessions"
-            if os.environ.get("XDG_RUNTIME_DIR") else Path(f"/tmp/agent-desktop-sessions-{os.getuid()}"))
-    )
-    base.mkdir(mode=0o700, parents=True, exist_ok=True)
+    try:
+        base = session_base.verified()
+    except session_base.SessionBaseError as error:
+        raise SystemExit(f"e2e: {error}") from error
     suite = Path(os.environ.get("AGENT_DESKTOP_E2E_SUITE")
                  or tempfile.mkdtemp(prefix="e2e-suite-", dir=base)).resolve()
     suite.mkdir(parents=True, exist_ok=True)
```

**File**: `tests/e2e-linux/runner/session.py` (modified, +5/-5)
```diff
@@ -12,6 +12,7 @@
 from pathlib import Path
 
 from oracle import proc as process
+from runner import session_base
 from runner.session_environment import _PAYLOAD, _ENV_KEYS
 HARNESS_ROOT = Path(__file__).resolve().parent.parent
 REPO_ROOT = HARNESS_ROOT.parent.parent
@@ -335,11 +336,10 @@ def start_tier(name: str, deadline: float):
     release_file = work_dir / f"{name}.release"
     for marker in (env_file, Path(f"{env_file}.tmp"), release_file):
         marker.unlink(missing_ok=True)
-    base = Path(
-        os.environ.get("AGENT_DESKTOP_SESSION_BASE")
-        or (Path(os.environ["XDG_RUNTIME_DIR"]) / "agent-desktop-sessions"
-            if os.environ.get("XDG_RUNTIME_DIR") else Path(f"/tmp/agent-desktop-sessions-{os.getuid()}"))
-    )
+    try:
+        base = session_base.verified()
+    except session_base.SessionBaseError as error:
+        raise TierUnavailable(f"{name}: the session base is not usable: {error}") from error
     existing = set(base.glob("rt.*"))
     child_env = dict(os.environ)
     child_env.update({
```

**File**: `tests/e2e-linux/runner/session_base.py` (added, +316/-0)
```diff
@@ -0,0 +1,316 @@
+"""Validates the live-session base directory and holds its display lock."""
+
+from __future__ import annotations
+
+import errno
+import fcntl
+import os
+import select
+import stat
+import sys
+from pathlib import Path
+
+BASE_ENV = "AGENT_DESKTOP_SESSION_BASE"
+RUNTIME_ENV = "XDG_RUNTIME_DIR"
+RUNTIME_LEAF = "agent-desktop-sessions"
+LOCK_NAME = "display.lock"
+
+_DIR_FLAGS = os.O_RDONLY | os.O_DIRECTORY | os.O_NOFOLLOW | os.O_CLOEXEC
+_LOCK_FLAGS = os.O_RDWR | os.O_CREAT | os.O_NOFOLLOW | os.O_CLOEXEC
+_MAX_LINKS = 16
+
+
+class SessionBaseError(RuntimeError):
+    """The session base or its display lock cannot be trusted."""
+
+
+class _Missing(Exception):
+    """A path component does not exist yet."""
+
+
+class _Symlink(Exception):
+    """A component is a symlink, carrying the facts that decide whether it is followed."""
+
+    def __init__(self, name: str, owner: int, target: str) -> None:
+        super().__init__(name)
+        self.owner = owner
+        self.target = target
+
+
+def resolve(env=None) -> Path:
+    """Returns the configured session base without reading the file system."""
+    env = os.environ if env is None else env
+    if env.get(BASE_ENV):
+        return Path(env[BASE_ENV])
+    if env.get(RUNTIME_ENV):
+        return Path(env[RUNTIME_ENV]) / RUNTIME_LEAF
+    return Path(f"/tmp/{RUNTIME_LEAF}-{os.geteuid()}")
+
+
+def ensure_private(path, *, euid=None) -> Path:
+    """Creates the base if missing and returns the verified canonical path.
+
+    Every ancestor outside the base must be owned by this user or by root and
+    free of group and world write permission, or be a root-owned sticky
+    directory such as `/tmp`. The base itself must be a directory this user
+    owns with no group or world write bit. A symlink is refused as the base and
+    followed above it only when root owns it.
+    """
+    euid = os.geteuid() if euid is None else euid
+    fd, walked = _open_chain(_segments(Path(path)), euid)
+    os.close(fd)
+    return Path("/").joinpath(*walked)
+
+
+def verified(env=None) -> Path:
+    """Ensures the base, exports the verified canonical path, and returns it."""
+    base = ensure_private(resolve(env))
+    os.environ[BASE_ENV] = str(base)
+    return base
+
+
+def _open_lock_file(base, euid: int) -> int:
+    base_fd, _ = _open_chain(_segments(Path(base)), euid)
+    try:
+        try:
+            fd = os.open(LOCK_NAME, _LOCK_FLAGS, 0o600, dir_fd=base_fd)
+        except OSError as error:
+            raise SessionBaseError(f"cannot open {base}/{LOCK_NAME}: {error}") from error
+        try:
+            _require_lock(os.fstat(fd), base, euid)
+            os.fchmod(fd, 0o600)
+        except BaseException:
+            os.close(fd)
+            raise
+    finally:
+        os.close(base_fd)
+    return fd
+
+
+def main(argv=None) -> int:
+    """Runs the `ensure-base` and `hold-lock` helpers used by the shell wrappers."""
+    args = list(sys.argv[1:] if argv is None else argv)
+    try:
+        if len(args) == 2 and args[0] == "ensure-base":
+            print(ensure_private(args[1]))
+        elif len(args) == 3 and args[0] == "hold-lock":
+            _hold_lock(args[1], args[2])
+        else:
+            print("usage: session_base.py ensure-base PATH | hold-lock BASE READY",
+                  file=sys.stderr)
+            return 2
+    except (OSError, SessionBaseError) as error:
+        print(f"session-base: {error}", file=sys.stderr)
+        return 1
+    return 0
+
+
+def _hold_lock(base: str, ready: str) -> None:
+    """Takes the display lock unless standard input closes first, then holds it until it closes."""
+    fd = _open_lock_file(base, os.geteuid())
+    try:
+        if not _wait_for_lock(fd):
+            return
+        _mark_ready(ready)
+        _wait_for_parent()
+    finally:
+        os.close(fd)
+
+
+def _wait_for_lock(fd: int) -> bool:
+    while True:
+        try:
+            fcntl.flock(fd, fcntl.LOCK_EX | fcntl.LOCK_NB)
+            return True
+        except BlockingIOError:
+            if _parent_gone():
+                return False
+
+
+def _parent_gone() -> bool:
+    if sys.stdin is None:
+        return True
+    try:
+        readable = select.select([sys.stdin], [], [], 0.05)[0]
+    except (OSError, ValueError):
+        return True
+    return bool(readable) and sys.stdin.read(1) == ""
+
+
+def _mark_ready(ready: str) -> None:
+    temporary = f"{ready}.{os.getpid()}"
+    try:
+        with open(temporary, "w", encoding="ascii") as stream:
+            stream.write("LOCKED\n")
+            stream.flush()
+            os.fsync(stream.fileno())
+        os.replace(temporary, ready)
+    except OSError as error:
+        raise SessionBaseError(f"cannot report the lock in {ready}: {error}") from error
+
+
+def _wait_for_parent() -> None:
+    try:
+        while sys.stdin.read(4096):
+            continue
+    except (OSError, ValueError):
+        return
+
+
+def _segments(path: Path)
```

**File**: `tests/e2e-linux/session/private-mutter-shell.sh` (modified, +8/-6)
```diff
@@ -21,12 +21,18 @@ set -euo pipefail
 [ "${1:-}" = "--" ] && shift
 [ $# -gt 0 ] || { echo "usage: private-mutter-shell.sh [--] command [args...]" >&2; exit 2; }
 
+here=$(cd "$(dirname "$0")" && pwd)
+# shellcheck source=tests/e2e-linux/session/session-base.sh
+. "$here/session-base.sh"
+base=$(ad_session_base)
+
 log=$AGENT_DESKTOP_PRIVATE_SESSION
 xvfb_pid=
 shell_pid=
 primer_pid=
 
 stop_all() {
+  ad_session_unlock
   if [ -n "$primer_pid" ]; then
     kill "$primer_pid" 2>/dev/null || true
     wait "$primer_pid" 2>/dev/null || true
@@ -43,10 +49,7 @@ stop_all() {
 trap stop_all EXIT
 
 display=
-base=${AGENT_DESKTOP_SESSION_BASE:-${XDG_RUNTIME_DIR:+$XDG_RUNTIME_DIR/agent-desktop-sessions}}
-base=${base:-/tmp/agent-desktop-sessions-$(id -u)}
-exec 9> "$base/display.lock"
-flock 9
+ad_session_lock "$base" "$log" || exit 1
 for candidate in $(seq 200 249); do
   [ -e "/tmp/.X11-unix/X$candidate" ] || [ -e "/tmp/.X$candidate-lock" ] && continue
   display=":$candidate"
@@ -62,8 +65,7 @@ for _ in $(seq 1 50); do
 done
 [ -S "/tmp/.X11-unix/X${display#:}" ] || { echo "private-mutter-shell: Xvfb did not start" >&2; exit 1; }
 kill -0 "$xvfb_pid"
-flock -u 9
-exec 9>&-
+ad_session_unlock
 
 # The outer wrapper pushed its own display into the activation environment before this
 # display existed, so a bus-activated app (Terminal, Files) would map there instead of
```

---

### Incident Patch 3: `8ed86804` (2026-12-10)
**Commit Message**: fix(macos): open clipboard helper nonblocking before regular-file checks (#884)

**File**: `crates/macos/src/input/clipboard/clipboard_helper_identity.rs` (modified, +5/-2)
```diff
@@ -60,14 +60,17 @@ impl HelperIdentity {
 
     /// Opens the helper without following a symlink and proves the open file
     /// descriptor still matches the verified identity, so a replacement in a
-    /// shared directory cannot redirect the bytes that get staged.
+    /// shared directory cannot redirect the bytes that get staged. The open is
+    /// non-blocking so a FIFO substituted for the helper returns immediately
+    /// instead of waiting for a writer before the regular-file check rejects
+    /// it; regular-file reads ignore `O_NONBLOCK`.
     pub(crate) fn open_verified(&self) -> Result<std::fs::File, AdapterError> {
         let path = CString::new(self.path.as_os_str().as_bytes())
             .map_err(|_| invalid("Helper path contains an interior NUL byte"))?;
         let fd = unsafe {
             libc::open(
                 path.as_ptr(),
-                libc::O_RDONLY | libc::O_NOFOLLOW | libc::O_CLOEXEC,
+                libc::O_RDONLY | libc::O_NOFOLLOW | libc::O_CLOEXEC | libc::O_NONBLOCK,
             )
         };
         if fd < 0 {
```

**File**: `crates/macos/src/input/clipboard/clipboard_helper_identity_tests.rs` (modified, +64/-0)
```diff
@@ -62,6 +62,70 @@ fn helper_identity_rejects_acl_write_access_on_helper() {
     std::fs::remove_dir(root).unwrap();
 }
 
+#[test]
+fn a_fifo_in_place_of_the_helper_is_rejected_without_blocking() {
+    let root = fixture_root();
+    let helper = root.join(protocol::HELPER_BASENAME);
+    create_helper(&helper);
+    let identity = HelperIdentity::read(helper.clone()).unwrap();
+
+    std::fs::remove_file(&helper).unwrap();
+    make_fifo(&helper);
+
+    assert_helper_invalid(&identity.revalidate().unwrap_err());
+    assert_helper_invalid(&open_on_background(identity));
+
+    std::fs::remove_file(helper).unwrap();
+    std::fs::remove_dir(root).unwrap();
+}
+
+#[test]
+fn open_verified_rejects_a_fifo_whose_recorded_identity_matches() {
+    use std::os::unix::fs::MetadataExt;
+    let root = fixture_root();
+    let helper = root.join(protocol::HELPER_BASENAME);
+    make_fifo(&helper);
+    let metadata = std::fs::symlink_metadata(&helper).unwrap();
+    let identity = HelperIdentity {
+        path: helper.clone(),
+        device: metadata.dev(),
+        inode: metadata.ino(),
+        owner: metadata.uid(),
+        mode: metadata.mode(),
+        links: metadata.nlink(),
+        ancestors: Vec::new(),
+    };
+
+    assert_helper_invalid(&open_on_background(identity));
+
+    std::fs::remove_file(helper).unwrap();
+    std::fs::remove_dir(root).unwrap();
+}
+
+fn make_fifo(path: &std::path::Path) {
+    let native = CString::new(path.as_os_str().as_bytes()).unwrap();
+    assert_eq!(unsafe { libc::mkfifo(native.as_ptr(), 0o700) }, 0);
+}
+
+fn open_on_background(identity: HelperIdentity) -> AdapterError {
+    let (send, receive) = std::sync::mpsc::channel();
+    std::thread::spawn(move || send.send(identity.open_verified()).unwrap());
+    receive
+        .recv_timeout(std::time::Duration::from_secs(2))
+        .expect("opening a substituted helper must not block waiting for a writer")
+        .expect_err("a FIFO is never a valid clipboard helper")
+}
+
+fn assert_helper_invalid(error: &AdapterError) {
+    assert_eq!(error.code, ErrorCode::ActionNotSupported);
+    let kind = error
+        .details
+        .as_ref()
+        .and_then(|details| details.get("kind"))
+        .and_then(serde_json::Value::as_str);
+    assert_eq!(kind, Some("clipboard_helper_invalid"), "{}", error.message);
+}
+
 fn fixture_root() -> std::path::PathBuf {
     use std::sync::atomic::{AtomicUsize, Ordering};
     static NEXT: AtomicUsize = AtomicUsize::new(0);
```

**File**: `crates/macos/src/input/clipboard/clipboard_helper_stage.rs` (modified, +6/-1)
```diff
@@ -13,7 +13,12 @@ use super::clipboard_helper_protocol as protocol;
 const GROUP_WRITE: u32 = 0o020;
 const WORLD_WRITE: u32 = 0o002;
 const STICKY: u32 = 0o1000;
-const PRIVATE_FLAGS: i32 = libc::O_NOFOLLOW | libc::O_CLOEXEC;
+/// Flags for every open inside the private staging directory. The open is
+/// non-blocking so a FIFO in place of a staged entry is rejected by the
+/// following metadata read instead of waiting for a peer: a read-only open
+/// succeeds at once and a write-only one fails with `ENXIO`, while regular
+/// files ignore the flag.
+const PRIVATE_FLAGS: i32 = libc::O_NOFOLLOW | libc::O_CLOEXEC | libc::O_NONBLOCK;
 
 /// An executable helper path that is safe to spawn: the original path when no
 /// shared directory can swap it, or a verified copy inside a private 0o700
```

**File**: `crates/macos/src/system/screenshot.rs` (modified, +1/-1)
```diff
@@ -205,7 +205,7 @@ mod imp {
         deadline.ensure_remaining()?;
         let file = std::fs::OpenOptions::new()
             .read(true)
-            .custom_flags(libc::O_CLOEXEC | libc::O_NOFOLLOW)
+            .custom_flags(libc::O_CLOEXEC | libc::O_NOFOLLOW | libc::O_NONBLOCK)
             .open(path)
             .map_err(|error| AdapterError::internal(format!("open screenshot: {error}")))?;
         let metadata = file
```

#### Recent Merged Pull Requests:
- **PR #897** (2026-12-10): fix(linux): replace shared /tmp interaction lease fallback with anchored passwd home (@lahfir)
- **PR #896** (2026-12-10): fix(linux): recheck focused consent before every global press batch (@lahfir)
- **PR #895** (2026-12-10): fix(linux): quantize pointer coordinates before portal-frame and output checks (@lahfir)
- **PR #894** (2026-12-10): fix(linux): refuse headless app-scoped Wayland presses and recheck active focus per batch (@lahfir)
- **PR #893** (2026-12-10): laf/fix linux wayland socket namespace (@lahfir)
- **PR #890** (2026-12-10): laf/fix windows atomic protected private files (@lahfir)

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

## X. notifications): keep post-delivery retry semantics when cleanup fails

**RULE**:
When implementing operations in `crates/core/src/actions/delivery_semantics.rs`, engineers MUST enforce rigorous boundary validation, safe state transitions, and memory/concurrency invariants as established by production defect remediation in vercel-labs/agent-desktop. All inputs crossing module boundaries must be explicitly verified before state persistence.

**WHY**:
Prevents defects observed in production commit `ae1b9af0`: notifications): keep post-delivery retry semantics when cleanup fails. Unvalidated execution paths cause runtime exceptions, race conditions, and silent state corruption under concurrent workloads.

**WHEN TO APPLY**:
Subsystems managing Rust data structures, boundary deserialization, API parsing, or resource lifecycles matching `crates/core/src/actions/delivery_semantics.rs`.

**VERIFIED IMPLEMENTATION PATTERN**:
```rust
// Verified production-grade fix pattern:
use crate::{AdapterError, DeliveryDisposition, RetryDisposition};

/// Guidance for a teardown failure that followed a completed operation: name
/// the state to inspect, never the mutation to re-run.
const CLEANUP_AFTER_DELIVERY: &str = "The operation already ran, but cleaning up its session \
                                      failed. Inspect the current desktop state before taking \
                                      further action.";
    /// The monotonic delivery lattice: `NotDelivered`, `DeliveryUncertain`,
    /// `DeliveredUnverified`, then `DeliveredVerified`. `Unknown` rises to any
    /// known floor, and an already stronger disposition is never lowered.
    pub const fn at_least(self, floor: Self) -> Self {
        if floor.rank() > self.rank() {
            floor
        } else {
            self
        }
    }

    const fn rank(self) -> u8 {
        match self {
            Self::Unknown => 0,
            Self::NotDelivered => 1,
            Self::DeliveryUncertain => 2,
            Self::DeliveredUnverified => 3,
            Self::DeliveredVerified => 4,
        }
    }

    /// Merges a session's result with the outcome of tearing that session down.
    ///

```

**NEGATIVE CONSTRAINT**:
```rust
// Induced defect failure mode:
use crate::{DeliveryDisposition, RetryDisposition};
```

**VERIFICATION METHOD**:
Automated regression test asserting that input states reproducing defect `ae1b9af0` are properly handled with clean fallback behavior.


## 3. Application to AI-Builder-Brain Project Construction
- **Applied Blueprints**: `astro-tailwind-v4`, `fullstack-ai-saas`, `universal-native-factory`
- **Regression Shield**: Prevents architectural drift across construction cycles.
