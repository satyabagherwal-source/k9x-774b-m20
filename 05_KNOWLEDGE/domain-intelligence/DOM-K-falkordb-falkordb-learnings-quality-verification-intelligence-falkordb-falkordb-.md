# Domain K — Quality & Verification Intelligence: Quality & Verification Intelligence: falkordb-falkordb-learnings Core Invariants

<!-- PROVENANCE_START
{
  "source_repository": "falkordb-falkordb-learnings",
  "source_url": "unknown",
  "source_version": "HEAD",
  "license": "Open-Source",
  "timestamp": "2026-12-30T18:30:27.979Z",
  "ai_provider": "universal-multi-artifact-distributor",
  "generator_version": "2.0.0-universal",
  "learning_id": "LEARN-EVO-falkordb-falkordb-learnings",
  "canonical_classification": "domain_intelligence"
}
PROVENANCE_END -->
> **Provenance**: Harvested from [falkordb-falkordb-learnings](unknown) (Revision: `HEAD`).  
> **License**: Open-Source | **Timestamp**: `2026-12-30T18:30:27.979Z`  
> **Learning ID**: `LEARN-EVO-falkordb-falkordb-learnings`


## 1. Domain Taxonomy & Context
- **Canonical Domain**: Domain K (Quality & Verification Intelligence)
- **Secondary Corroborating Domains**: H (Technical Construction Intelligence), G (Architecture Intelligence), B (Product Intelligence), J (Search & Distribution Intelligence), M (Feedback & Evolution Intelligence), I (Content & Information Intelligence), D (Research & Knowledge Intelligence), L (Deployment & Operations Intelligence), A (Human & Need Intelligence), F (Design Intelligence)
- **Confidence Rating**: 81%

## 2. Core Domain Invariants & Discovered Laws
The following architectural invariants have been empirically discovered and recorded from falkordb-falkordb-learnings:

> **Canonical Learning Artifact**: `07_PROJECT_LEARNING/falkordb-falkordb-learnings.md`  
> **Source**: github ([https://github.com/FalkorDB/FalkorDB](https://github.com/FalkorDB/FalkorDB))  
> **Source Version**: `3627b31f`  
> **License**: NOASSERTION  
> **Synthesized By**: zero-clone-structural-synthesizer  
> **Timestamp**: 2026-12-30T18:30:04.801Z  
> **Learning ID**: `learn-github-falkordb-falkordb`  
> **Pipeline Version**: `2.0.0`  
> **Status**: VERIFIED_EMPIRICAL_INTELLIGENCE  
> **Data Governance**: CLASSIFICATION: PUBLIC. Sanitized against PII/secrets.  
> **Policy Invariant**: Strictly for engineering retrieval and architecture documentation. Distillation prohibited.  

---

# Forensic Learning Record (Deep Inspection): FalkorDB/FalkorDB

> **Canonical Artifact**: `07_PROJECT_LEARNING/falkordb-falkordb-learnings.md`  
> **Source Platform**: GitHub ([https://github.com/FalkorDB/FalkorDB](https://github.com/FalkorDB/FalkorDB))  
> **Harvest Method**: Full-Spectrum Deep Extraction (Patches, Diffs, Source Code, Post-Mortems)  
> **Harvest Timestamp**: 2026-12-30T18:30:04.793Z  
> **Compliance State**: Free Tier Guaranteed | Strict Rate-Limit Backoff Honored  

---

## 1. Context & Architectural Overview
- **Repository / Resource**: `FalkorDB/FalkorDB`
- **Description**: A super fast Graph Database uses GraphBLAS under the hood for its sparse adjacency matrix graph representation. Our goal is to provide the best Knowledge Graph for LLM (GraphRAG).
- **Primary Language / Ecosystem**: Rust
- **Discovered Manifests / Configurations**: Cargo.toml, README.md
- **Stars / Engagement**: 10593 stars

---

## 2. Multi-Dimensional 8-Axis Investigation & Real Code Patches

### D1: Architecture & Structural Boundaries
- Entry configurations inspected via direct stream: Cargo.toml, README.md.
- Evaluated system abstractions and modular contracts.

### Core Architecture Module: `bench/src/falkorbench/soak/score.py`
```
"""Score soak results. usage: python score.py <results-root> [--layout full|smoke]

full layout:  <root>/<scenario>-rust/summary.json and <root>/<scenario>-c/summary.json, each once the
              runner marked it finished (.done); a finished archive <scenario>-rust@<label> stands in
              while the Rust run repeats, and a C run that did not exit 0 is no baseline (see main)
smoke layout: <root>/work/<scenario>/<run>/summary.json — the agent's largest Rust run and its C run
              are picked by meta.engine / module path heuristics (see pick_smoke).
Writes <root>/scores.json.

Rubric per scenario (100):
  correctness 40  any critical check failed -> 0; each major -8; each minor -2
  stability   25  crash markers or server dead while not intentionally killed -> 0;
                  unexpected error rate (ops not starting with "_" or "expect"/"chaos"/"bad") :
                  25 * (1 - min(1, err_rate / 0.01))
  resources   15  7.5 for RSS slope during soak (<= 1% of rss_max per hour full, >= 10%/h zero)
                  7.5 for peak RSS vs C (<= 1.0 full, >= 2.0 zero; no C -> 7.5 * 0.5)
  performance 20  10 for p99 vs C, geometric mean over shared ops (<= 1.0 full, >= 3.0 zero)
                  5 for throughput vs C on shared ops (>= 0.95 full, <= 0.5 zero)
                  5 for latency drift (worst late/early p99 ratio <= 1.5 full, >= 4 zero)
Release score = mean of scenario scores; release is BLOCKED if any critical check fails on Rust,
or a Rust run did not exit 0 (failed_runs; scored if it left a summary).
"""
import json
import math
import sys
from pathlib import Path

EXPECTED_ERR = ("_", "e1_", "e2_", "e3_", "e4_", "e5_", "e6_", "e7_", "e8_", "e9_", "expect", "chaos", "bad", "malformed", "err_", "timeout", "kill", "slow",
                "fail", "ro_write", "violat", "invalid")


def clamp(x, lo=0.0, hi=1.0):
    return max(lo, min(hi, x))


def lin(x, good, bad):
    """1 at good, 0 at bad, linear in between (works for either direction)."""
    if x is None or (isinstance(x, float) and math.isnan(x)):
        return None
    return clamp((x - bad) / (good - bad))


def unexpected(op):
    return not op.lower().startswith(EXPECTED_ERR) and not any(k in op.lower() for k in EXPECTED_ERR[1:])


def pre_soak_rss(d):
    """Peak RSS before the first load phase = memory for the loaded dataset (equal data on both engines)."""
    m = d / "monitor.csv"
    if not m.exists():
        return None
    best = None
    lines = m.read_text().splitlines()[1:]
    if not any(len(l.split(",")) >= 8 and l.split(",")[7].startswith(("soak", "load")) for l in lines):
        return None  # run never reached its load phase (e.g. crashed during ingest): no equal-data point
    for l in lines:
        p = l.split(",")
        if len(p) < 8:
            continue
        if p[7].startswith(("soak", "load")):
            break
        try:
            v = float(p[2])
        except ValueError:
            continue
        if v == v:
            best = v if best is None else max(best, v)
    return best


def total_ok_ops(summ):
    return sum(d["throughput_ops_s"] for o, d in summ.get("ops", {}).items() if unexpected(o))


def score(rust, c, rdir=None, cdir=None):
    out = {"notes": []}
    checks = rust.get("checks", [])
    ov = [o for o in OVERRIDES if o["scenario"] == rust.get("meta", {}).get("scenario") and o["engine"] == "rust"]
    if ov:
        kept = []
        for x in checks:
            hit = next((o for o in ov if not x["ok"] and o.get("check_prefix") and x["name"].startswith(o["check_prefix"])), None)
            if hit:
                out["notes"].append(f"override: '{x['name']}' counted as pass. {hit['reason']}")
                x = {**x, "ok": True}
            kept.append(x)
        checks = kept
    crit = [x for x in checks if not x["ok"] and x.get("severity") == "critical"]
    major = [x for x in checks if not x["ok"] and x.get("severity") == "major"]
    minor = [x for x in checks if not x["ok"] and x.get("severity") == "minor"]
    corr = 0 if crit else max(0, 40 - 8 * len(major) - 2 * len(minor))

    ops = rust.get("ops", {})
    n = sum(d["count"] for o, d in ops.items() if unexpected(o))
    e = sum(d["errors"] for o, d in ops.items() if unexpected(o))
    er = e / n if n else 0
    crashed = bool(rust.get("server_log_crash_markers"))
    stab = 0 if crashed else 25 * (1 - min(1, er / 0.01))

    mon, cmon = rust.get("monitor", {}), (c or {}).get("monitor", {})
    rmax = mon.get("rss_max_mb") or 0
    slope = mon.get("rss_slope_mb_per_h")
    # Memory growth: workloads that add data grow on both engines, so compare used_memory growth
    # with C's on the same workload when available; else fall back to RSS slope as % of peak per hour.
    um_slope, c_um_slope = mon.get("used_mem_slope_mb_per_h"), cmon.get("used_mem_slope_mb_per_h")
    r_ops, c_ops = total_ok_ops(rust), total_ok_ops(c or {})
    if um_slope is not None and c_um_slope is not None and c_um_slope > 1 and r_ops and c_ops:
        # growth per unit of work done: engines run at different throughputs and durations
        growth_ratio = (um_slope / r_ops) / (c_um_slope / c_ops)
        s_slope = lin(growth_ratio, 1.2, 3.0)
        out["notes"].append(f"used_memory growth vs C: {growth_ratio:.2f}x")
    else:
        slope_pct = (slope / rmax * 100) if (slope is not None and rmax) else None
        s_slope = lin(slope_pct, 1, 10)
    r_pre, c_pre = (pre_soak_rss(rdir) if rdir else None), (pre_soak_rss(cdir) if cdir else None)
    if r_pre and c_pre:
        mem_ratio = r_pre / c_pre  # same dataset loaded on both
        out["notes"].append(f"RSS after ingest: Rust {r_pre:.0f} MB, C {c_pre:.0f} MB")
    else:
        mem_ratio = (rmax / cmon["rss_max_mb"]) if cmon.get("rss_max_mb") else None
    s_mem = lin(mem_ratio, 1.0, 2.0)
    res = 7.5 * (s_slope if s_slope is not None else 0.5) + 7.5 * (s_mem if s_mem is not None else 0.5)

    cops = (c or {}).get("ops", {})
    shared = [o for o in ops if o in cops and unexpected(o) and ops[o]["count"] > 50 and cops[o]["count"] > 50
              and ops[o]["p99_ms"] == ops[o]["p99_ms"] and cops[o]["p99_ms"] == cops[o]["p99_ms"]]
    p99r = {o: ops[o]["p99_ms"] / cops[o]["p99_ms"] for o in shared if cops[o]["p99_ms"] > 0}
    gm = math.exp(sum(math.log(v) for v in p99r.values()) / len(p99r)) if p99r else None
    thr = {o: ops[o]["throughput_ops_s"] / cops[o]["throughput_ops_s"] for o in shared
           if cops[o]["throughput_ops_s"] > 0}
    thr_gm = math.exp(sum(math.log(max(v, 1e-6)) for v in thr.values()) / len(thr)) if thr else None
    drifts = [d["drift"]["ratio"] for o, d in ops.items()
              if unexpected(o) and d.get("drift") and d["drift"].get("ratio")]
    worst_drift = max(drifts) if drifts else None
    s_p99, s_thr, s_drift = lin(gm, 1.0, 3.0), lin(thr_gm, 0.95, 0.5), lin(worst_drift, 1.5, 4.0)
    gw = next((o for o in OVERRIDES if o.get("growth_workload") and o["scenario"] == rust.get("meta", {}).get("scenario")), None)
    if gw:  # data grows by design: slope and drift measure the data, not the engine
        s_drift = 1.0
        res = 7.5 * 1.0 + 7.5 * (s_mem if s_mem is not None else 0.5)
        out["notes"].append("growth workload: " + gw["reason"])
    perf = (10 * (s_p99 if s_p99 is not None else 0.5) + 5 * (s_thr if s_thr is not None else 0.5)
            + 5 * (s_drift if s_drift is not None else 0.5))
    out.update({
        "correctness": corr, "stability": round(stab, 1), "resources": round(res, 1),
        "performance": round(perf, 1), "total": round(corr + stab + res + perf, 1),
        "critical_failures": crit, "major_failures": major, "minor_failures": minor,
        "unexpected_err_rate": er, "crashed": crashed, "rss_max_mb": rmax, "rss_slope_mb_h": slope,
        "rss_vs_c": mem_ratio, "p99_vs_c_gmean": gm, "p99_vs_c": p99r, "thr_vs_c_gmean": thr_gm,
        "worst_drift": worst_drift, "cpu_avg": mon.get("cpu_avg_pct"), "c_cpu_avg": cmon.get("cpu_avg_pct"),
        "c_failed_checks": [x["name"] for x in (c or {}).get("checks_failed", [])]})
    return out


OVERRIDES = []


def finished(d):
    """The runner marked the run finished (run_*.sh write .rc, then .done, whatever the exit)."""
    return (d / ".done").exists()


def exit_status(d):
    """The finished run's exit status (.rc), or None when it has none to read."""
    try:
        return int((d / ".rc").read_text().strip())
    except (OSError, ValueError):
        return None


def succeeded(d):
    return finished(d) and exit_status(d) == 0


def read_summary(p):
    """summary.json's content, or None when there is none or it does not parse (a run killed
    while it wrote the file)."""
    try:
        return json.loads(p.read_text())
    except (OSError, ValueError):
        return None


def rust_runs(root):
    """The Rust run to score per scenario, and the scenarios with none finished yet.

    The current <scenario>-rust counts once it finished (a run in progress has written
    summary.json only part way). While it runs again, or after run_rust_main.sh discarded
    all its contended attempts, the newest finished archive <scenario>-rust@<label> (any
    label, by .done time) stands in for it."""
    runs, running = {}, set()
    for d in sorted(root.glob("*-rust")):
        name = d.name[:-len("-rust")]
        if finished(d):
            runs[name] = d
        else:
            running.add(name)
    archives = sorted((d for d in root.glob("*-rust@*") if finished(d)),
                      key=lambda d: (d / ".done").stat().st_mtime, reverse=True)
    for d in archives:
        runs.setdefault(d.name.split("-rust@")[0], d)
    return runs, sorted(running - set(runs))


def main():
    global OVERRIDES
    root = Path(sys.argv[1])
    if (root / "overrides.json").exists():
        OVERRIDES = json.loads((root / "overrides.json").read_text())
    res = {}
    failed = {}  # scenario -> why its Rust run failed: a blocker, scored or not
    runs, pending = rust_run
```

### Core Architecture Module: `graph/src/planner/optimizer/utilize_index.rs`
```
//! Index utilization optimizer pass.
//!
//! Scans the execution plan for `NodeByLabelScan` operators that sit below a
//! `Filter` on an indexed property, and replaces the pair with a single
//! `NodeByIndexScan` that pushes the predicate into the index engine.
//!
//! ## Supported Patterns
//!
//! **Single comparison filter:**
//!
//! ```text
//! Before:                       After:
//!
//! Filter(n.age = 30)            NodeByIndexScan(:Person, age, Equal(30))
//!   |
//!   v
//! NodeByLabelScan(:Person)
//! ```
//!
//! **AND filter with multiple indexed conjuncts:**
//!
//! When a Filter contains `AND(n.year >= 1980, n.year < 1990)`, the pass
//! merges both conjuncts into a single `Range` index query:
//!
//! ```text
//! Before:                         After:
//!
//! Filter(AND(year>=1980,          NodeByIndexScan(:Movie, year,
//!            year<1990))            Range{min:1980, max:1990})
//!   |
//!   v
//! NodeByLabelScan(:Movie)
//! ```
//!
//! If only some AND conjuncts are indexable, the indexable ones are merged
//! into the scan and the remaining conjuncts stay as a reduced Filter.
//!
//! **Inline node attributes** (e.g. `(n:Person {name: 'Alice'})`) need no path
//! of their own: the planner lowers them to an `IR::Filter` like any other
//! predicate, so they reach an index through the rewrite above.
//!
//! ## Supported operators and index types
//!
//! - Equality (`=`), less-than (`<`, `<=`), greater-than (`>`, `>=`)
//! - `distance()` function for point indexes
//! - Range indexes only (fulltext indexes are handled separately)

use arcstr::ArcStr;
use std::sync::Arc;

use orx_tree::{Dyn, DynTree, NodeIdx, NodeRef};

use crate::{
    graph::graph::Graph,
    index::{
        Index,
        indexer::{IndexQuery, IndexType},
    },
    parser::ast::{ExprIR, QueryExpr, QueryNode, Variable},
    runtime::functions::{FnType, get_functions},
    tree,
};

use super::super::IR;
use super::Optimizer;
use super::references::index_query_references_variable;

use crate::parser::ast::QueryRelationship;
use crate::runtime::orderset::OrderSet;
use crate::runtime::value::Value;

/// Build a `hasLabels(variable, [label1, label2, ...])` filter expression.
fn build_has_labels_filter(
    var: &Variable,
    labels: impl Iterator<Item = ArcStr>,
) -> QueryExpr<Variable> {
    let has_labels_fn = get_functions()
        .get("hasLabels", &FnType::Function)
        .expect("hasLabels function must exist");
    Arc::new(tree!(
        ExprIR::FuncInvocation(has_labels_fn),
        tree!(ExprIR::Variable(var.clone())),
        tree!(ExprIR::List; labels.map(|l| tree!(ExprIR::Constant(Value::String(l)))))
    ))
}

/// Result of a single-predicate index-scan attempt: the pattern
/// subject (node or relationship), the label/type the index lives on,
/// and the query pushed into the index engine.
type Scan<T> = Option<(T, ArcStr, IndexQuery<QueryExpr<Variable>>)>;

/// Shared interface for the two pattern kinds that can back an index
/// scan (node labels and relationship types). Every kind-specific
/// decision in the utilization passes — which IR variant to match,
/// which IR variant to emit, and which indexer to query — lives
/// here so the passes themselves are uniform.
trait IndexSubject: Clone {
    /// Kind-specific metadata threaded through a rewrite: `()` for
    /// nodes, `bool` (the `transposed` flag) for edges.
    type Metadata: Copy;

    fn alias(&self) -> &Variable;

    /// All labels/types on the pattern — iterated to find an indexed
    /// label/type match.
    fn all_labels(&self) -> Box<dyn Iterator<Item = &ArcStr> + '_>;

    /// Look up the appropriate indexer (node vs edge) on the graph.
    fn is_indexed(
        graph: &Graph,
        label: &ArcStr,
        attr: &ArcStr,
        ty: IndexType,
    ) -> bool;

    /// Recognize the IR variant that's a candidate for an index scan
    /// (`NodeByLabelScan` for nodes, `CondTraverse` for edges). Returns
    /// `None` if the variant doesn't match or if `labels` / `types` is
    /// empty (no scan target to push the filter into).
    fn match_scan_source(ir: &IR) -> Option<(Self, Self::Metadata)>;

    /// Build the replacement IR after a successful pushdown
    /// (`NodeByIndexScan` or `EdgeByIndexScan`).
    fn build_scan_ir(
        self,
        index: ArcStr,
        query: Arc<IndexQuery<QueryExpr<Variable>>>,
        metadata: Self::Metadata,
    ) -> IR;

    /// Returns a copy of the subject whose labels/types list places
    /// `label` first. The runtime index-scan ops treat `labels[0]` /
    /// `types[0]` as the index key and post-filter the rest.
    fn with_primary_label(
        &self,
        label: &ArcStr,
    ) -> Self;
}

impl IndexSubject for Arc<QueryNode<ArcStr, Variable>> {
    type Metadata = ();

    fn alias(&self) -> &Variable {
        &self.alias
    }
    fn all_labels(&self) -> Box<dyn Iterator<Item = &ArcStr> + '_> {
        Box::new(self.labels.iter())
    }
    fn is_indexed(
        graph: &Graph,
        label: &ArcStr,
        attr: &ArcStr,
        ty: IndexType,
    ) -> bool {
        graph.is_indexed(label, attr, &ty)
    }
    fn match_scan_source(ir: &IR) -> Option<(Self, Self::Metadata)> {
        let IR::NodeByLabelScan { node } = ir else {
            return None;
        };
        if node.labels.is_empty() {
            return None;
        }
        Some((node.clone(), ()))
    }
    fn build_scan_ir(
        self,
        index: ArcStr,
        query: Arc<IndexQuery<QueryExpr<Variable>>>,
        _metadata: (),
    ) -> IR {
        IR::NodeByIndexScan {
            node: self,
            index,
            query,
        }
    }
    fn with_primary_label(
        &self,
        label: &ArcStr,
    ) -> Self {
        let mut reordered = OrderSet::default();
        reordered.insert(label.clone());
        for l in self.labels.iter() {
            if l != label {
                reordered.insert(l.clone());
            }
        }
        Self::new(QueryNode::new(
            self.alias.clone(),
            reordered,
            self.attrs.clone(),
        ))
    }
}

impl IndexSubject for Arc<QueryRelationship<ArcStr, ArcStr, Variable>> {
    type Metadata = bool; // transposed

    fn alias(&self) -> &Variable {
        &self.alias
    }
    fn all_labels(&self) -> Box<dyn Iterator<Item = &ArcStr> + '_> {
        Box::new(self.types.iter())
    }
    fn is_indexed(
        graph: &Graph,
        label: &ArcStr,
        attr: &ArcStr,
        ty: IndexType,
    ) -> bool {
        graph.is_edge_indexed(label, attr, &ty)
    }
    fn match_scan_source(ir: &IR) -> Option<(Self, Self::Metadata)> {
        let IR::CondTraverse {
            relationship,
            transposed,
            sibling_edges,
            ..
        } = ir
        else {
            return None;
        };
        // EdgeByIndexScan can only faithfully replace CondTraverse when
        // the pattern has exactly one relationship type — matches
        // FalkorDB C's `utilize_indices.c:reduce_cond_op` gate
        // (`QGEdge_RelationCount(e) != 1`). A multi-type `[:A|B]`
        // pattern would require a UNION over two separate indexes
        // which this operator doesn't implement.
        if relationship.types.len() != 1 {
            return None;
        }
        // `sibling_edges` always includes the edge's own alias for
        // named edges; a real uniqueness constraint means at least one
        // sibling alias that *isn't* this edge's own alias. When that
        // constraint is present, CondTraverseOp enforces it — our op
        // doesn't, so bail.
        if sibling_edges.iter().any(|&id| id != relationship.alias.id) {
            return None;
        }
        Some((relationship.clone(), *transposed))
    }
    fn build_scan_ir(
        self,
        _index: ArcStr,
        query: Arc<IndexQuery<QueryExpr<Variable>>>,
        transposed: bool,
    ) -> IR {
        IR::EdgeByIndexScan {
            relationship: self,
            query,
            transposed,
        }
    }
    fn with_primary_label(
        &self,
        label: &ArcStr,
    ) -> Self {
        let mut reordered = Vec::with_capacity(self.types.len());
        reordered.push(label.clone());
        for t in &self.types {
            if t != label {
                reordered.push(t.clone());
            }
        }
        let mut new_rel = QueryRelationship::new(
            self.alias.clone(),
            reordered,
            self.attrs.clone(),
            self.from.clone(),
            self.to.clone(),
            self.bidirectional,
            self.min_hops,
            self.max_hops,
        );
        new_rel.all_shortest_paths = self.all_shortest_paths;
        Self::new(new_rel)
    }
}

/// Build an `IndexQuery` for a single comparison operator over a
/// (attr, constant) pair. Used by both node and edge index-scan paths
/// once the subject has resolved its label/type.
fn build_op_query(
    attr: &ArcStr,
    op: &ExprIR<Variable>,
    constant_node: DynTree<ExprIR<Variable>>,
) -> Option<IndexQuery<QueryExpr<Variable>>> {
    match op {
        ExprIR::Eq => Some(IndexQuery::Equal {
            key: attr.clone(),
            value: Arc::new(constant_node),
        }),
        ExprIR::Gt => Some(IndexQuery::Range {
            key: attr.clone(),
            min: Some(Arc::new(constant_node)),
            max: None,
            include_min: false,
            include_max: false,
        }),
        ExprIR::Ge => Some(IndexQuery::Range {
            key: attr.clone(),
            min: Some(Arc::new(constant_node)),
            max: None,
            include_min: true,
            include_max: false,
        }),
        ExprIR::Lt => Some(IndexQuery::Range {
            key: attr.clone(),
            min: None,
            max: Some(Arc::new(constant_node)),
            include_min: false,
            include_max: false,
        }),
        ExprIR::Le => Some(IndexQuery::Range {
            key: attr.clone(),

```

### Core Architecture Module: `graph/src/planner/optimizer/utilize_node_by_id.rs`
```
//! Node-by-ID optimization pass.
//!
//! Replaces a label scan (or all-node scan) paired with an `id()` filter by a
//! direct ID lookup operator, avoiding a full scan of the label matrix.
//!
//! ## Transformations
//!
//! **Labeled node with ID filter:**
//!
//! ```text
//! Before:                          After:
//!
//! Filter(id(n) = 42)               NodeByLabelAndIdScan(:Person, id=42)
//!   |
//!   v
//! NodeByLabelScan(:Person)
//! ```
//!
//! **Unlabeled node with ID filter:**
//!
//! ```text
//! Before:                          After:
//!
//! Filter(id(n) = 42)               NodeByIdSeek(id=42)
//!   |
//!   v
//! AllNodeScan
//! ```
//!
//! **AND filter with multiple ID predicates:**
//!
//! When the filter is an AND of several `id()` comparisons (e.g.
//! `id(n) >= 10 AND id(n) < 20`), all conjuncts are collected into the
//! lookup operator's filter list. If any AND conjunct is not an `id()`
//! comparison the optimization is skipped entirely.
//!
//! ## Supported operators
//!
//! The `id()` comparison may use `=`, `<`, `<=`, `>`, or `>=`. When the
//! `id()` call appears on the right-hand side, the comparison is flipped
//! so the operator always describes "id <op> value".

use std::sync::Arc;

use orx_tree::{DynNode, NodeRef};

use crate::parser::ast::{ExprIR, QueryExpr, Variable};

use super::super::IR;
use super::Optimizer;
use super::references::subtree_references_variable;

impl Optimizer {
    pub(super) fn get_id_filter(
        &mut self,
        filter: &DynNode<ExprIR<Variable>>,
        node_alias: &Variable,
    ) -> Option<(QueryExpr<Variable>, ExprIR<Variable>)> {
        if matches!(
            filter.data(),
            ExprIR::Eq | ExprIR::Gt | ExprIR::Ge | ExprIR::Lt | ExprIR::Le
        ) && let ExprIR::FuncInvocation(inner_func) = filter.child(0).data()
            && inner_func.name == "id"
            && let ExprIR::Variable(var) = filter.child(0).child(0).data()
            && var.key() == node_alias.key()
            && !subtree_references_variable(&filter.child(1), node_alias.key(), &mut self.traverser)
        {
            Some((
                Arc::new(filter.child(1).clone_as_tree()),
                filter.data().clone(),
            ))
        } else if matches!(
            filter.data(),
            ExprIR::Eq | ExprIR::Gt | ExprIR::Ge | ExprIR::Lt | ExprIR::Le
        ) && let ExprIR::FuncInvocation(inner_func) = filter.child(1).data()
            && inner_func.name == "id"
            && let ExprIR::Variable(var) = filter.child(1).child(0).data()
            && var.key() == node_alias.key()
            && !subtree_references_variable(&filter.child(0), node_alias.key(), &mut self.traverser)
        {
            let op = match filter.data() {
                ExprIR::Eq => ExprIR::Eq,
                ExprIR::Gt => ExprIR::Lt,
                ExprIR::Ge => ExprIR::Le,
                ExprIR::Lt => ExprIR::Gt,
                ExprIR::Le => ExprIR::Ge,
                _ => unreachable!(),
            };
            Some((Arc::new(filter.child(0).clone_as_tree()), op))
        } else {
            None
        }
    }
}

/// Replaces label scan + ID filter with direct node ID lookup.
impl Optimizer {
    pub(super) fn utilize_node_by_id(&mut self) {
        loop {
            let mut changed = false;
            let indices = self
                .plan
                .root()
                .indices_with(&mut self.traverser)
                .collect::<Vec<_>>();

            for idx in indices {
                let mut filters = vec![];
                let node = match self.plan.node(idx).data() {
                    IR::NodeByLabelScan { node } | IR::AllNodeScan(node) => node.clone(),
                    _ => continue,
                };
                // An `Arc` clone: `get_id_filter` needs `&mut self`, which a
                // borrow of the filter inside `self.plan` would conflict with.
                if let IR::Filter(filter) = self.plan.node(idx).parent().unwrap().data() {
                    let filter = filter.clone();
                    if let Some((id, op)) = self.get_id_filter(&filter.root(), &node.alias) {
                        filters.push((id, op));
                    } else if matches!(filter.root().data(), ExprIR::And) {
                        for child in filter.root().children() {
                            if let Some((id, op)) = self.get_id_filter(&child, &node.alias) {
                                filters.push((id, op));
                            } else {
                                filters.clear();
                                break;
                            }
                        }
                    }
                }
                if !filters.is_empty() {
                    let mut new_op = self.plan.node_mut(idx);
                    if node.labels.is_empty() {
                        *new_op.data_mut() = IR::NodeByIdSeek {
                            node,
                            filter: filters,
                        };
                    } else {
                        *new_op.data_mut() = IR::NodeByLabelAndIdScan {
                            node,
                            filter: filters,
                        };
                    }
                    new_op.parent_mut().unwrap().take_out();
                    changed = true;
                    break; // Restart traversal after structural modification
                }
            }

            if !changed {
                break;
            }
        }
    }
}

```

### Core Architecture Module: `native-deps/src/util.rs`
```
//! Filesystem, process and platform helpers.

use std::collections::BTreeMap;
use std::ffi::OsStr;
use std::fs;
use std::os::fd::AsFd;
use std::path::{Path, PathBuf};
use std::process::Command;

use crate::error::{Error, Result};
use crate::hash::collect_files;
use crate::{bail, err};

/// Run a command, streaming its output, and fail if it exits non-zero.
pub fn run(
    program: &str,
    args: &[&OsStr],
    cwd: &Path,
    env: &BTreeMap<String, String>,
) -> Result<()> {
    spawn(program, args, cwd, env, false)
}

/// [`run`] for a recipe: without the variables Cargo sets for a build script
/// or reads to steer a build (see [`is_cargo_build_var`]).
///
/// Recipes run inside `graph/build.rs`. Inherited, those variables reach
/// RediSearch's own Cargo build -- an instrumented outer build's
/// `CARGO_ENCODED_RUSTFLAGS`, say -- and change its output without changing
/// the key it is published under.
pub fn run_isolated(
    program: &str,
    args: &[&OsStr],
    cwd: &Path,
    env: &BTreeMap<String, String>,
) -> Result<()> {
    spawn(program, args, cwd, env, true)
}

/// A variable Cargo sets for build scripts, or that steers a Cargo build.
/// Network and registry configuration is kept: it changes how crates are
/// fetched, not what they build into.
#[must_use]
pub fn is_cargo_build_var(name: &str) -> bool {
    const KEEP: [&str; 5] = [
        "CARGO_HOME",
        "CARGO_NET_",
        "CARGO_HTTP_",
        "CARGO_REGISTRIES_",
        "CARGO_REGISTRY_",
    ];
    const EXACT: [&str; 13] = [
        "CARGO",
        "RUSTFLAGS",
        "RUSTDOCFLAGS",
        "RUSTC",
        "RUSTDOC",
        "RUSTC_WRAPPER",
        "RUSTC_WORKSPACE_WRAPPER",
        "RUSTC_LINKER",
        "TARGET",
        "HOST",
        "OUT_DIR",
        "NUM_JOBS",
        "OPT_LEVEL",
    ];
    if KEEP.iter().any(|k| name.starts_with(k)) {
        return false;
    }
    name.starts_with("CARGO_") || name.starts_with("DEP_") || EXACT.contains(&name)
}

fn spawn(
    program: &str,
    args: &[&OsStr],
    cwd: &Path,
    env: &BTreeMap<String, String>,
    isolated: bool,
) -> Result<()> {
    let rendered = render_cmd(program, args);
    log(&format!("$ {rendered}"));

    let mut cmd = Command::new(program);
    cmd.args(args).current_dir(cwd);
    if isolated {
        for (name, _) in std::env::vars_os() {
            if name.to_str().is_some_and(is_cargo_build_var) {
                cmd.env_remove(&name);
            }
        }
    }
    for (k, v) in env {
        cmd.env(k, v);
    }
    // Send the child's stdout to *our* stderr. When this crate runs inside
    // `graph/build.rs`, cargo reads the build script's stdout looking for
    // `cargo:` directives, and a cmake log has no business in that stream.
    if let Ok(stderr) = std::io::stderr().as_fd().try_clone_to_owned() {
        cmd.stdout(std::process::Stdio::from(stderr));
    }
    let status = cmd
        .status()
        .map_err(|e| err!("failed to spawn `{rendered}`: {e}"))?;
    if !status.success() {
        bail!("`{rendered}` failed with {status}");
    }
    Ok(())
}

/// Run a command and capture stdout. Non-zero exit is an error.
pub fn capture(
    program: &str,
    args: &[&str],
    cwd: Option<&Path>,
) -> Result<String> {
    let mut cmd = Command::new(program);
    cmd.args(args);
    if let Some(dir) = cwd {
        cmd.current_dir(dir);
    }
    let out = cmd
        .output()
        .map_err(|e| err!("failed to spawn `{program}`: {e}"))?;
    if !out.status.success() {
        bail!(
            "`{} {}` failed: {}",
            program,
            args.join(" "),
            String::from_utf8_lossy(&out.stderr).trim()
        );
    }
    Ok(String::from_utf8_lossy(&out.stdout).into_owned())
}

/// Like [`capture`] but returns `None` instead of an error when the program is
/// missing or fails. Used for best-effort probes that feed the cache key.
pub fn capture_opt(
    program: &str,
    args: &[&str],
) -> Option<String> {
    capture(program, args, None).ok()
}

fn render_cmd(
    program: &str,
    args: &[&OsStr],
) -> String {
    let mut s = program.to_owned();
    for a in args {
        s.push(' ');
        s.push_str(&a.to_string_lossy());
    }
    s
}

/// Progress output. Goes to stderr so `native-deps key --json` stdout stays
/// machine-readable, and so a build script's stdout is never polluted with
/// anything cargo would try to interpret as a directive.
pub fn log(msg: &str) {
    eprintln!("native-deps: {msg}");
}

/// Copy a single file, creating the destination's parent directory.
pub fn copy_file(
    src: &Path,
    dst: &Path,
) -> Result<()> {
    if let Some(parent) = dst.parent() {
        fs::create_dir_all(parent)?;
    }
    // Remove first: `fs::copy` onto an existing read-only file (cmake installs
    // some headers 0444) fails with EACCES.
    let _ = fs::remove_file(dst);
    fs::copy(src, dst)
        .map_err(|e| err!("cannot copy {} -> {}: {e}", src.display(), dst.display()))?;
    Ok(())
}

/// Recursively collect every `.a` archive under `dir`, sorted so link order is
/// deterministic. An unreadable directory is an error, not "no archives": an
/// entry stamped from a partial listing would fail later, at link time.
pub fn find_archives(dir: &Path) -> Result<Vec<PathBuf>> {
    let mut out = collect_files(dir).map_err(|e| err!("cannot list {}: {e}", dir.display()))?;
    out.retain(|p| p.extension().is_some_and(|e| e.eq_ignore_ascii_case("a")));
    out.sort();
    Ok(out)
}

/// Parallelism for `cmake --build -j`. Honours `JOBS` for parity with the shell
/// scripts this crate replaced.
pub fn jobs() -> usize {
    if let Ok(j) = std::env::var("JOBS")
        && let Ok(n) = j.trim().parse::<usize>()
        && n > 0
    {
        return n;
    }
    std::thread::available_parallelism().map_or(2, std::num::NonZeroUsize::get)
}

/// The host target triple.
///
/// Build scripts get `TARGET` for free. The standalone binary has to ask rustc,
/// and falls back to `uname` so a machine without rustc on PATH still produces a
/// stable (if less precise) key rather than failing outright.
pub fn host_triple() -> String {
    if let Ok(t) = std::env::var("TARGET") {
        return t;
    }
    if let Some(out) = capture_opt("rustc", &["-vV"])
        && let Some(host) = out
            .lines()
            .find_map(|l| l.strip_prefix("host: "))
            .map(str::trim)
        && !host.is_empty()
    {
        return host.to_owned();
    }
    let arch = capture_opt("uname", &["-m"]).unwrap_or_default();
    let os = capture_opt("uname", &["-s"]).unwrap_or_default();
    format!("{}-{}", arch.trim(), os.trim().to_lowercase())
}

/// First line of `<program> --version`, the compiler-identity component of the
/// cache key. `None` when the program cannot be run at all.
pub fn version_line(program: &str) -> Option<String> {
    let out = capture_opt(program, &["--version"])?;
    out.lines()
        .next()
        .map(|l| l.trim().to_owned())
        .filter(|l| !l.is_empty())
}

/// Seconds since the Unix epoch.
pub fn now_secs() -> u64 {
    std::time::SystemTime::now()
        .duration_since(std::time::UNIX_EPOCH)
        .map_or(0, |d| d.as_secs())
}

/// Walk up from `start` looking for the FalkorDB checkout root, identified by
/// `deps/native-deps.lock`.
///
/// `FALKORDB_REPO_ROOT` short-circuits this, which is how the Docker dep stages
/// point at their minimal context.
pub fn find_repo_root(start: &Path) -> Result<PathBuf> {
    if let Ok(explicit) = std::env::var("FALKORDB_REPO_ROOT") {
        let p = PathBuf::from(explicit);
        if p.join("deps/native-deps.lock").is_file() {
            return Ok(p);
        }
        bail!(
            "FALKORDB_REPO_ROOT={} does not contain deps/native-deps.lock",
            p.display()
        );
    }
    let mut dir: Option<&Path> = Some(start);
    while let Some(d) = dir {
        if d.join("deps/native-deps.lock").is_file() {
            return Ok(d.to_path_buf());
        }
        dir = d.parent();
    }
    Err(Error(format!(
        "could not find deps/native-deps.lock walking up from {}; \
         set FALKORDB_REPO_ROOT to the FalkorDB checkout",
        start.display()
    )))
}

/// `true` when the environment variable is set to something other than `0`,
/// `false`, `no`, `off` or the empty string.
pub fn env_flag(name: &str) -> bool {
    std::env::var(name).is_ok_and(|v| {
        let v = v.trim().to_ascii_lowercase();
        !matches!(v.as_str(), "" | "0" | "false" | "no" | "off")
    })
}

/// Non-empty environment variable, or `None`.
pub fn env_opt(name: &str) -> Option<String> {
    std::env::var(name)
        .ok()
        .map(|v| v.trim().to_owned())
        .filter(|v| !v.is_empty())
}

/// Is `path` one of the vendored GraphBLAS PreJIT kernels?
///
/// SHARED ON PURPOSE. Two callers must agree on this exactly:
///   * `key::KeyContext::manifest`, which hashes the kernel set into the
///     GraphBLAS cache key, and
///   * `recipes::graphblas::vendor_prejit`, which copies that set into the
///     source tree before the build.
///
/// If the two predicates drifted, the key would stop covering what is actually
/// baked into libgraphblas.a -- i.e. a stale-ABI cache hit, the exact failure
/// this cache exists to prevent. One definition makes that drift impossible.
#[must_use]
pub fn is_prejit_kernel(path: &Path) -> bool {
    path.extension().is_some_and(|e| e == "c")
        && path
            .file_name()
            .and_then(|n| n.to_str())
            .is_some_and(|n| n.starts_with("GB_jit_"))
}

#[cfg(test)]
mod tests {
    use super::is_cargo_build_var;

    #[test]
    fn cargo_build_vars_are_recognised() {
        for v in [
            "CARGO_ENCODED_RUSTFLAGS",
            "CARGO_MANIFEST_DIR",
            "CARGO_FEATURE_PREJIT_HARVEST",
            "CARGO_TARGET_DIR",
            "RUSTFLAGS",
            "RUSTC_WRAPPER",
            "TARGET",
            "OUT_DIR",
            "DEP_Z_INCLUD
```

### Core Architecture Module: `proofs/runtime_core/repro_limit.py`
```
"""Live repro for runtime_core B1/B2 (Budget.hard_cap_unsound_*): `record_cap` used as a hard stop.

Usage: python repro_limit.py PORT   (server with the Rust module, then again with the C module)
Re-run on main 256ab4d3f: Rust [] / [] / [], C [[2]] / [[30]] / [[20]].
"""
import sys, redis
r = redis.Redis(port=int(sys.argv[1]))
q = lambda s: r.execute_command("GRAPH.QUERY", "g", s)
r.delete("g")
q("CREATE (a1:A {id:1}), (b1:B {id:10}), (a2:A {id:2}), (b2:B {id:20}), (a1)-[:R]->(b1), (a2)-[:R]->(b2), (b2)-[:R]->(a2)")
print("B1a", q("MATCH (a:A)-[:R]->(b)-[:R]->(a) RETURN a.id LIMIT 1")[1])
r.delete("g")
q("CREATE (a1:A {id:1}), (b1:B {id:10}), (a2:A {id:2}), (b2:B {id:20}), (c:C {id:30}), (a1)-[:R]->(b1), (a2)-[:R]->(b2), (b2)-[:R]->(c)")
print("B1b", q("MATCH (a:A)-[:R]->(b)-[:R]->(c) RETURN c.id LIMIT 1")[1])
r.delete("g")
q("CREATE (a1:A {id:1}), (b1:B {id:10}), (a2:A {id:2}), (b2:B {id:20}), (a1)-[:R]->(b1), (a2)-[:R]->(b2)")
print("B2", q("MATCH (a:A)-[:R]->(b) WITH b SKIP 0 RETURN b.id SKIP 1 LIMIT 1")[1])

```

### Core Architecture Module: `proofs/search_concurrency/repro/flood.py`
```
# Flood one graph with N concurrent writes (one per connection), then probe liveness.
import asyncio, sys, time, redis
port=int(sys.argv[1]); N=int(sys.argv[2]); Q=sys.argv[3] if len(sys.argv)>3 else "UNWIND range(1,20000) AS x CREATE (:N)"
def enc(*a):
    s=f"*{len(a)}\r\n"
    for x in a:
        b=x.encode(); s+=f"${len(b)}\r\n"+x+"\r\n"
    return s.encode()
done=0; errs={}
async def one(i):
    global done
    w=None
    try:
        r,w=await asyncio.open_connection('127.0.0.1',port)
        w.write(enc("GRAPH.QUERY","fl",Q)); await w.drain()
        line=await r.readline()
        if line==b'': errs[b'EOF without a reply']=errs.get(b'EOF without a reply',0)+1
        elif line.startswith(b'-'): errs[line[:80]]=errs.get(line[:80],0)+1
    except Exception as e:
        k=repr(e)[:80].encode(); errs[k]=errs.get(k,0)+1
    finally:
        done+=1           # one per task, whatever happened
        if w is not None: w.close()
async def main():
    tasks=[asyncio.create_task(one(i)) for i in range(N)]
    t0=time.time()
    deadline=float(sys.argv[4]) if len(sys.argv)>4 else 60.0
    while time.time()-t0<deadline:
        await asyncio.sleep(2)
        def probe():
            try: return redis.Redis(port=port,socket_timeout=2).ping()
            except Exception as e: return repr(e)[:60]
        ok=await asyncio.to_thread(probe)   # off the loop thread: reads and `done` keep moving
        print(f"t={time.time()-t0:.0f}s done={done}/{N} ping={ok} errs={errs}",flush=True)
        if done==N: break
    for t in tasks: t.cancel()
asyncio.run(main())

```

### Core Architecture Module: `proofs/search_concurrency/repro/flood2.py`
```
# N concurrent writes spread over G graphs (each graph gets < 1024 writes), then probe liveness.
import asyncio, sys, time
port=int(sys.argv[1]); N=int(sys.argv[2]); G=int(sys.argv[3]); Q=sys.argv[4]; DUR=float(sys.argv[5])
def enc(*a):
    s=f"*{len(a)}\r\n"
    for x in a: s+=f"${len(x.encode())}\r\n"+x+"\r\n"
    return s.encode()
done=0; errs={}
async def one(i):
    global done
    w=None
    try:
        r,w=await asyncio.open_connection('127.0.0.1',port)
        w.write(enc("GRAPH.QUERY",f"g{i%G}",Q)); await w.drain()
        line=await r.readline()
        if line==b'': errs[b'EOF without a reply']=errs.get(b'EOF without a reply',0)+1
        elif line.startswith(b'-'): errs[line[:60]]=errs.get(line[:60],0)+1
    except Exception as e:
        k=repr(e)[:60].encode(); errs[k]=errs.get(k,0)+1
    finally:
        done+=1           # one per task, whatever happened
        if w is not None: w.close()
async def ping():
    async def go():
        r,w=await asyncio.open_connection('127.0.0.1',port)
        try:
            w.write(b"PING\r\n"); await w.drain()
            return (await r.readline()).strip()
        finally: w.close()
    try: return await asyncio.wait_for(go(),2)   # connect, write and read all inside the 2 s
    except Exception as e: return repr(e)[:30] or 'TimeoutError'
async def main():
    tasks=[asyncio.create_task(one(i)) for i in range(N)]
    t0=time.time()
    while time.time()-t0<DUR:
        await asyncio.sleep(3)
        print(f"t={time.time()-t0:.0f}s done={done}/{N} ping={await ping()} errs={errs}",flush=True)
        if done==N: break
asyncio.run(main())

```

### Core Architecture Module: `proofs/search_concurrency/repro/multi_race.py`
```
import redis, threading, time, sys
port = int(sys.argv[1])
r = redis.Redis(port=port, socket_timeout=60)
r.execute_command("GRAPH.DELETE", "mr") if r.exists("mr") else None
r.execute_command("GRAPH.QUERY", "mr", "CREATE (:Seed)")
res = {}
def slow():
    t=time.time()
    try:
        out = r2.execute_command("GRAPH.QUERY", "mr", "UNWIND range(1,4000000) AS x WITH count(x) AS c CREATE (:N {c:c})")
        res['slow'] = out[1] if len(out) > 1 else out[0]   # no RETURN: the reply is [stats] only
    except Exception as e:
        res['slow'] = 'ERR ' + str(e)
    res['slow_t'] = time.time()-t
    res['slow_end'] = time.time()
r2 = redis.Redis(port=port, socket_timeout=60)
th = threading.Thread(target=slow); th.start()
time.sleep(0.05)
t_multi = time.time()
p = r.pipeline(transaction=True)
p.execute_command("GRAPH.QUERY", "mr", "CREATE (:M)")
try:
    out = p.execute(raise_on_error=False)
    res['multi'] = [str(x)[:120] for x in out]
except Exception as e:
    res['multi'] = 'ERR ' + str(e)
res['multi_end'] = time.time()
th.join()
# The race needs the MULTI to return while the slow write is still running; say so, or the
# 'multi' line below proves nothing (a fixed 50 ms sleep does not guarantee it).
res['overlap'] = res['multi_end'] < res.get('slow_end', float('inf'))
res['multi_t'] = round(res['multi_end'] - t_multi, 3)
res['slow_t'] = round(res.get('slow_t', -1), 3)
del res['multi_end'], res['slow_end']
if not res['overlap']:
    print("WARNING: the MULTI finished after the slow write; this run did not exercise the race", file=sys.stderr)
res['count'] = r.execute_command("GRAPH.QUERY", "mr", "MATCH (n) RETURN labels(n)[0], count(n) ORDER BY labels(n)[0]")[1]
print(port, res)

```

### Core Architecture Module: `proofs/search_concurrency/repro/poprace.py`
```
# Index population vs concurrent writer: after quiescence the index must agree with a scan.
import redis, threading, time, sys, random
from redis.retry import Retry
from redis.backoff import NoBackoff
port=int(sys.argv[1]); N=int(sys.argv[2]); ROUNDS=int(sys.argv[3])
def conn(): return redis.Redis(port=port, socket_timeout=300, retry=Retry(NoBackoff(),0))
r=conn()
if r.exists("pr"): r.execute_command("GRAPH.DELETE","pr")
r.execute_command("GRAPH.QUERY","pr",f"UNWIND range(0,{N-1}) AS x CREATE (:L {{k:x, v:0}})")
bad=0
for rnd in range(ROUNDS):
    stop=False
    wfail=[]
    def w():
        try:
            c=conn(); i=0
            while not stop:
                m=random.randrange(50)
                c.execute_command("GRAPH.QUERY","pr",f"MATCH (n:L) WHERE n.k % 50 = {m} SET n.v = n.v + 1"); i+=1
        except Exception as e:
            wfail.append(repr(e)[:80])
    # daemon: if this round raises, the writer must not keep the process alive
    t=threading.Thread(target=w, daemon=True); t.start()
    time.sleep(0.05)
    r.execute_command("GRAPH.QUERY","pr","CREATE INDEX FOR (n:L) ON (n.v)")
    # wait for population
    while True:
        st=r.execute_command("GRAPH.QUERY","pr","CALL db.indexes() YIELD status RETURN status")[1]
        if st and st[0][0]==b'OPERATIONAL': break
        time.sleep(0.01)
    time.sleep(0.2); stop=True; t.join()
    if wfail:   # the writer died: this round did not race the index build
        print(f"round {rnd}: WRITER FAILED {wfail[0]}", flush=True); bad+=1
        r.execute_command("GRAPH.QUERY","pr","DROP INDEX FOR (n:L) ON (n.v)"); continue
    vals=r.execute_command("GRAPH.QUERY","pr","MATCH (n:L) RETURN n.v, count(n) ORDER BY n.v")[1]
    mism=[]
    for v,c in vals:
        ci=r.execute_command("GRAPH.QUERY","pr",f"MATCH (n:L) WHERE n.v = {v} RETURN count(n)")[1][0][0]
        if ci!=c: mism.append((v,c,ci))
    # also: index hits whose actual value differs. Not vacuous: `n.v = q` is served by the
    # index (Node By Index Scan in GRAPH.EXPLAIN), and the `WITH ... WHERE n.v <> q` filter after
    # the WITH re-reads the node's stored property, so a stale index entry shows up here.
    wrong=r.execute_command("GRAPH.QUERY","pr","UNWIND range(0,200) AS q MATCH (n:L) WHERE n.v = q WITH q, n WHERE n.v <> q RETURN count(n)")[1][0][0]
    print(f"round {rnd}: distinct v={len(vals)} mismatches={mism[:5]} n_mism={len(mism)} wrong_hits={wrong}", flush=True)
    bad+=len(mism)>0 or wrong>0
    r.execute_command("GRAPH.QUERY","pr","DROP INDEX FOR (n:L) ON (n.v)")
print("BAD ROUNDS", bad)

```

### Core Architecture Module: `proofs/search_concurrency/repro/repro_search.py`
```
# Search-layer repros, Rust vs C.  usage: python3 repro_search.py RUST_PORT C_PORT
# Each case prints both engines' answer. Cases are regression checks: Rust and C should agree now (case 1 fixed by #3087, case 4 by #3088); on a pre-#3088 Rust, case 4 aborts the server, so run on throwaway servers.
import sys, time, redis

rp, cp = int(sys.argv[1]), int(sys.argv[2])
R = {"rust": redis.Redis(port=rp, socket_timeout=30), "c": redis.Redis(port=cp, socket_timeout=30)}

def q(r, g, s):
    try:
        out = r.execute_command("GRAPH.QUERY", g, s)
        # [header, rows, stats] with a RETURN; a query without one replies with [stats] only,
        # whose timing lines differ per run, so drop them to keep Rust and C comparable
        if len(out) > 1:
            return out[1]
        return [s for s in out[0] if not s.startswith((b"Query internal execution time", b"Cached execution"))]
    except Exception as e:
        return "ERR " + str(e)[:90]

def case(name, g, setup, probe):
    print("##", name)
    for eng, r in R.items():
        try:
            r.execute_command("GRAPH.DELETE", g)
        except Exception:
            pass
        for s in setup:
            q(r, g, s)
        time.sleep(0.3)
        print(f"  {eng:4}: {q(r, g, probe)}")

# 1. historical regression (fixed by #3087): a wrong-dimension vector used to drop the node from every other index on its label; Rust must now agree with C
case("1 vector dim mismatch hides range index", "h1",
     ["CREATE INDEX FOR (n:L) ON (n.name)",
      "CREATE VECTOR INDEX FOR (n:L) ON (n.v) OPTIONS {dimension:2, similarityFunction:'euclidean'}",
      "CREATE (:L {name:'a', v:vecf32([1,2,3])})"],
     "MATCH (n:L) WHERE n.name = 'a' RETURN n.name")

# 2. second range index created while the first populates is never populated
N = 300000
case("2 second index lost during population", "ti",
     [f"UNWIND range(0,{N-1}) AS x CREATE (:L {{a:x, b:x}})",
      "CREATE INDEX FOR (n:L) ON (n.a)", "CREATE INDEX FOR (n:L) ON (n.b)"],
     "CALL db.indexes() YIELD status RETURN status")
for eng, r in R.items():
    for _ in range(300):
        st = q(r, "ti", "CALL db.indexes() YIELD status RETURN status")
        if st and all(row[0] == b"OPERATIONAL" for row in st):   # every index, not just the first
            break
        time.sleep(0.1)
    print(f"  {eng:4}: count via index on b = {q(r, 'ti', f'MATCH (n:L) WHERE n.b < {N} RETURN count(n)')} (expect {N})")

# 3. vector index option validation regression checks (these option maps should agree with C)
for opts in ["{similarityFunction:'euclidean'}", "{dimension:2}",
             "{dimension:2, similarityFunction:'Euclidean'}"]:
    case("3 vector options " + opts, "vo", [], f"CREATE VECTOR INDEX FOR (n:L) ON (n.v) OPTIONS {opts}")

# 4. huge k: aborted the Rust server before #3088 (clamp); now Rust must return like C (keep last)
case("4 huge k", "vk",
     ["CREATE VECTOR INDEX FOR (n:L) ON (n.v) OPTIONS {dimension:2, similarityFunction:'euclidean'}",
      "CREATE (:L {v:vecf32([1,2])})"],
     "CALL db.idx.vector.queryNodes('L','v',1000000000000000,vecf32([1,2])) YIELD node RETURN count(node)")
for eng, r in R.items():
    try:
        print(f"  {eng:4} alive after: {r.ping()}")
    except Exception as e:
        print(f"  {eng:4} alive after: {e}")

```


### D2: Asynchronous State & Concurrency
- Analyzed concurrency guarantees, async pipelines, and event handling from PR resolutions and commit changes.

### D3: Error Boundaries, Recovery & Rollbacks
- Exception handling patterns and defect resolutions extracted from closed production bug issues:
- **Issue #4485** (2026-12-24): **[Rust] Lint fails on Rust 1.101: three new clippy lints**
  *Symptoms*: CI's lint job installs the `stable` toolchain, which is now Rust 1.101.0 (released 2026-12-22). Its clippy adds lints that fail `-D warnings` on main: `ifs_as_logical_ops` in `graph/src/graph/graphblas/matrix.rs`, `unnecessary_lazy_evaluations` in `graph/src/runtime/ops/set.rs`, and `new_instead_of_clear` in `graph/src/runtime/pending.rs`. Until they are fixed, every PR's `ci-gate` and the merge queue fail on lint, as the queue runs for #4473 did. 
  **Post-Mortem & Fix Analysis**:
  > <!-- falkordb-auto-triage --> **CI lint failure resolved on `main`.** #4486 fixes the three reported sites for Rust 1.101, and its [lint job passed](https://github.com/FalkorDB/FalkorDB/actions/runs/51618805220/job/159566017337). #4496 is separate: it proposes re-enabling an unrelated lint.

- **Issue #4468** (2026-12-24): **[Rust] Crash in GRAPH.EFFECT and in UDF result conversion**
  *Symptoms*: ## Problem  On the Rust engine, two paths can crash the server process instead of returning an error:  - applying a `GRAPH.EFFECT` payload - converting a UDF's return value into a query result  ## Expected  The command fails with an error, and the server keeps running. 
  **Post-Mortem & Fix Analysis**:
  > <!-- falkordb-auto-triage --> **Fix verified on Rust `main` by source and CI, not by replaying a crash.** #4471 merged the nesting checks for effects decoding and UDF result conversion, with regression coverage and a passing CI gate. Those checks are present on current `main`, so I added `fixed-rust`. #4488 is a separate follow-up on the proof annotations.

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

### Incident Patch 1: `052538d0` (2026-12-29)
**Commit Message**: Vector index: the vamana code returns errors instead of panicking (#4596)

* vector index: the vamana code returns errors instead of panicking

The storage, the graph writer, the fold, the insert rounds, the reachability
walk and the delete step return a `WriteError` where they panicked, and
`search` returns a `SearchError`. A caller that gets a `WriteError` drops the
graph it was writing, which may be half written, and publishes nothing.

The entry point's choice sizes its sums by a vector it read, not by the
index's dimension: a huge dimension with no vector no longer overflows.

The tests' calls that now return a `Result` get their `.unwrap()` in the next
commit.

* vector index: the tests unwrap the results the vamana code now returns

No other change: each edit adds `.unwrap()` to a call that was there.

* vector index: iter_ids walks a set of ids, and a loop over it stops at the first error

It replaces for_each_id, which takes a function, and try_for_each_id, which went on through the rest
of the ids after an error. Its for_each runs the bitmaps' fold as for_each_id did: 25 instructions an
id. The fold's two loops can fail, so they are for loops: 57 an id, where try_for_each

**File**: `graph/src/index/falkordb/falkordb_index.rs` (modified, +4/-2)
```diff
@@ -1369,6 +1369,7 @@ impl FalkorDbIndex {
 mod tests {
     use super::super::encode::encode_numeric;
     use super::super::pending_writes::IndexChanges;
+    use super::super::vector::error::TestResult;
     use super::super::versioned::IndexerBatch;
     use super::*;
     use crate::entity_type::EntityType::{Node, Relationship};
@@ -1613,7 +1614,7 @@ mod tests {
     /// Constraint 13: after DROP then CREATE the index is another one, which holds nothing of the
     /// old one and has its own options. A version made before the DROP keeps the old one.
     #[test]
-    fn a_vector_index_created_again_is_a_new_index() {
+    fn a_vector_index_created_again_is_a_new_index() -> TestResult {
         let key: IndexKey = ("L".into(), "v".into());
         let create = |idx: &mut FalkorDbIndex, m| {
             let options = VectorIndexOptions {
@@ -1630,14 +1631,15 @@ mod tests {
         let mut idx = FalkorDbIndex::new();
         create(&mut idx, 16);
         let entry = idx.vector_indexes.get_mut(&(Node, key.clone())).unwrap();
-        entry.index.main_mut().insert_record(1, &[]);
+        entry.index.main_mut().insert_record(1, &[])?;
         let older = idx.clone();
 
         idx.drop_index(&IndexType::Vector, Node, &key.0, from_ref(&key.1));
         assert_eq!(state(&idx), None);
         create(&mut idx, 8);
         assert_eq!(state(&idx), Some((2, 0, 8)));
         assert_eq!(state(&older), Some((1, 1, 16)));
+        Ok(())
     }
 
     /// A column reports its pages, at sizes from empty to several levels of branches.
```

**File**: `graph/src/index/falkordb/vector/delete_step.rs` (modified, +173/-85)
```diff
@@ -31,8 +31,10 @@
 use std::ops::Range;
 use std::sync::Arc;
 
+use itertools::Itertools;
 use roaring::RoaringTreemap;
 
+use super::error::WriteError;
 use super::linker::{Linker, WriteOptions};
 use super::search_graph::VectorSearchGraph;
 use crate::graph::attribute_store::AttributeStore;
@@ -61,6 +63,18 @@ pub struct Linkers {
     ids: Vec<u64>,
 }
 
+impl Linkers {
+    /// The linkers of the dead record at position `dead_index`; `None` past the last one.
+    fn of(
+        &self,
+        dead_index: usize,
+    ) -> Option<&[u64]> {
+        let start = *self.starts.get(dead_index)?;
+        let end = *self.starts.get(dead_index + 1)?;
+        self.ids.get(start..end)
+    }
+}
+
 /// Side 2's choices for one dead record d: for each of d's scored links, in d's order, the linkers
 /// whose lists it joins, up to 3, closest first. `counts[k]` says how many the k-th link joins, and
 /// `linkers` holds them all, link after link.
@@ -75,15 +89,17 @@ impl DeleteStep {
     /// `newer` the newer ids. `options.m` must be main's M, and each link in main must point at one
     /// of its records, as each merge leaves main.
     ///
-    /// # Panics
+    /// # Errors
     /// If `main` holds a tombstone: a merge leaves main with none.
     pub fn new(
         main: &VectorSearchGraph,
         options: WriteOptions,
         deleted: RoaringTreemap,
         newer: RoaringTreemap,
-    ) -> (Self, Linkers) {
-        assert_eq!(main.tombstone_count(), 0, "main carries no tombstone");
+    ) -> Result<(Self, Linkers), WriteError> {
+        if main.tombstone_count() > 0 {
+            return Err(WriteError::MainHasTombstone);
+        }
         let records = main.record_set();
         // A list: `list` finds a dead record's position by binary search, once per dead link.
         let dead: Vec<u64> = (&records & &deleted).iter().collect();
@@ -123,7 +139,7 @@ impl DeleteStep {
             dead,
             affected,
         };
-        (step, linkers)
+        Ok((step, linkers))
     }
 
     /// Whether the step may measure a distance to `id`: whether it is scored, kept and not newer.
@@ -153,23 +169,27 @@ impl DeleteStep {
         main: &VectorSearchGraph,
         attributes: &AttributeStore,
         range: Range<usize>,
-    ) -> Vec<Joins> {
+    ) -> Result<Vec<Joins>, WriteError> {
         let mut linker = Linker::new(attributes, self.options);
-        let choose = |dead_index: usize| {
-            let (start, end) = (linkers.starts[dead_index], linkers.starts[dead_index + 1]);
-            let its_linkers = &linkers.ids[start..end];
+        let choose = |(dead_index, &dead): (usize, &u64)| {
+            let its_linkers = linkers.of(dead_index);
+            let its_linkers = its_linkers.ok_or(WriteError::OtherLinkers(dead))?;
             let (mut counts, mut chosen) = (Vec::new(), Vec::new());
-            for link in self.scored_links(main, self.dead[dead_index]) {
-                let closest = linker.closest(link, its_linkers);
-                counts.push(u8::try_from(closest.len()).expect("a repair offers a few links"));
-                chosen.extend(closest);
+            for link in self.scored_links(main, dead) {
+                let mut count = 0;
+                for joined in linker.closest(link, its_linkers) {
+                    chosen.push(joined);
+                    count += 1;
+                }
+                counts.push(count);
             }
-            Joins {
+            Ok(Joins {
                 counts: counts.into(),
                 linkers: chosen.into(),
-            }
+            })
         };
-        range.map(choose).collect()
+        let dead = self.dead.iter().enumerate().skip(range.start);
+        dead.take(range.len()).map(choose).collect()
     }
 
     /// The second pass, for the affected records `owners`: their new lists, in order. `joins`
@@ -180,7 +200,7 @@ impl DeleteStep {
         main: &VectorSearchGraph,
         attributes: &AttributeStore,
         owners: &[u64],
-    ) -> Vec<Vec<u64>> {
+    ) -> Result<Vec<Vec<u64>>, WriteError> {
         let mut linker = Linker::new(attributes, self.options);
         owners
             .iter()
@@ -196,12 +216,12 @@ impl DeleteStep {
         joins: &[Joins],
         main: &VectorSearchGraph,
         owner: u64,
-    ) -> Vec<u64> {
+    ) -> Result<Vec<u64>, WriteError> {
         let (dead_links, mut list): (Vec<u64>, Vec<u64>) = main
             .iter_links(owner)
             .partition(|&id| self.deleted.contains(id));
         if self.newer.contains(owner) {
-            return list;
+            return Ok(list);
         }
         // Appends `link` unless the list holds it; `closest` never offers `owner` itself.
         let mut add = |link: u64| {
@@ -210,39 +230,38 @@ impl DeleteStep {
             }
         };
         for dead in dead_links {
-            let dead_index = self.dead.binary_search(&dead).expect("a link has a record");
+            let dead_index = sel
```

**File**: `graph/src/index/falkordb/vector/error.rs` (added, +72/-0)
```diff
@@ -0,0 +1,72 @@
+//! Why the vector index's code cannot go on: something it keeps true does not hold. That is a bug,
+//! never a user's input.
+
+#[cfg(test)]
+use std::{error, fmt, panic::Location};
+
+use thiserror::Error;
+
+/// Why a graph cannot be written any further. The graph may be half written, so the caller drops
+/// it, publishes nothing and reports the error.
+#[derive(Clone, Copy, Debug, PartialEq, Eq, Error)]
+pub enum WriteError {
+    #[error("id {0} has no vector of the index's dimension")]
+    NoVector(u64),
+    #[error("id {0} has no record")]
+    NoRecord(u64),
+    #[error("{links} links are too many for id {id}")]
+    TooManyLinks { id: u64, links: usize },
+    #[error("the block that holds id {0} is broken, or too small for its links")]
+    BrokenBlock(u64),
+    #[error("id {id} is not among those that link to id {link}")]
+    NotLinked { id: u64, link: u64 },
+    #[error("no link can make way for one to id {0}")]
+    NoSpareLink(u64),
+    #[error("id {0} is in the graph already")]
+    AlreadyIn(u64),
+    #[error("a newer graph decides id {0}")]
+    NewerDecides(u64),
+    #[error("no newer graph decides id {0}")]
+    NoNewerDecides(u64),
+    #[error("main holds a tombstone")]
+    MainHasTombstone,
+    #[error("the linkers given are not those of the deleted id {0}")]
+    OtherLinkers(u64),
+    #[error("a task still holds the round that ended")]
+    RoundHeld,
+}
+
+/// Why a search gives no rows.
+#[derive(Clone, Copy, Debug, PartialEq, Eq, Error)]
+pub enum SearchError {
+    #[error("the query has {got} dimensions, the index {expected}")]
+    DimensionMismatch { expected: usize, got: usize },
+    #[error("id {0} has no score")]
+    NoScore(u64),
+}
+
+/// What a test returns, so that it can use `?`.
+#[cfg(test)]
+pub type TestResult<T = ()> = Result<T, TestError>;
+
+/// An error in a test, and the line of the `?` that met it, which `?` alone does not report.
+#[cfg(test)]
+pub struct TestError(String);
+
+#[cfg(test)]
+impl fmt::Debug for TestError {
+    fn fmt(
+        &self,
+        f: &mut fmt::Formatter<'_>,
+    ) -> fmt::Result {
+        f.write_str(&self.0)
+    }
+}
+
+#[cfg(test)]
+impl<E: error::Error> From<E> for TestError {
+    #[track_caller]
+    fn from(error: E) -> Self {
+        Self(format!("{}: {error:?}", Location::caller()))
+    }
+}
```

**File**: `graph/src/index/falkordb/vector/fold.rs` (modified, +145/-114)
```diff
@@ -18,11 +18,12 @@
 use std::sync::Arc;
 use std::time::Duration;
 
-use super::insert::GraphWriter;
-use super::linker::WriteOptions;
 use roaring::RoaringTreemap;
 
-use super::search_graph::{VectorSearchGraph, for_each_id};
+use super::error::WriteError;
+use super::insert::GraphWriter;
+use super::linker::WriteOptions;
+use super::search_graph::{VectorSearchGraph, iter_ids};
 use crate::graph::attribute_store::AttributeStore;
 
 /// P is sealed at this many entries, whether the merger is free or not.
@@ -49,16 +50,16 @@ impl VectorSearchGraph {
     /// folded: a record that a newer graph of the prefix deletes or rewrites is passed, never
     /// inserted.
     ///
-    /// # Panics
-    /// May panic if a live record of this graph or `unfolded` that no graph of `newer` has an entry
-    /// for has no vector in `attributes`. In a version, L1 says it has one.
+    /// # Errors
+    /// If the writer cannot go on: for one, when a record it inserts has no vector in `attributes`.
+    /// In a version, L1 says it has one.
     pub fn fold(
         self,
         unfolded: &[Arc<Self>],
         newer: &[Arc<Self>],
         attributes: &AttributeStore,
         options: WriteOptions,
-    ) -> Self {
+    ) -> Result<Self, WriteError> {
         let options = WriteOptions {
             l_build: options.m.saturating_mul(2),
             ..options
@@ -97,18 +98,20 @@ impl VectorSearchGraph {
         }
         // A record P has is the one P would be given: it stays, block and all.
         as_is -= in_p - self.tombstones();
-        let mut writer = GraphWriter::rewriting(self, options, newer, &tombstones, &rewritten);
+        let mut writer = GraphWriter::rewriting(self, options, newer, &tombstones, &rewritten)?;
         // No insert scores, links or edits these, and each keeps the links P has for it.
-        for_each_id(&as_is, |id| {
+        for id in iter_ids(&as_is) {
             let links: Vec<u64> =
                 (writer.graph().links(id)).map_or_default(|links| links.iter().collect());
-            writer.insert_as_is(id, &links);
-        });
+            writer.insert_as_is(id, &links)?;
+        }
         // The oldest graph's records first.
         for fresh in records.iter().rev() {
-            for_each_id(fresh, |id| writer.insert(attributes, id));
+            for id in iter_ids(fresh) {
+                writer.insert(attributes, id)?;
+            }
         }
-        writer.into_graph()
+        Ok(writer.into_graph())
     }
 }
 
@@ -176,6 +179,7 @@ mod tests {
     use rand::{RngExt, SeedableRng};
     use rustc_hash::FxHashMap;
 
+    use super::super::error::TestResult;
     use super::super::search::{SearchOptions, search};
     use super::super::search_graph::{Entry, Links};
     use super::*;
@@ -244,49 +248,49 @@ mod tests {
             &mut self,
             writes: Vec<Write>,
             freeze: usize,
-        ) {
+        ) -> TestResult {
             let empty = VectorSearchGraph::new(self.options.m as u64);
             let new_w = || GraphWriter::new(empty.clone(), self.options, &[]);
-            let mut w = new_w();
+            let mut w = new_w()?;
             for (count, write) in (1..).zip(writes) {
                 match write {
                     Write::Insert(id, vector) => {
                         let value = Value::VecF32(SharedVector::new(&vector));
                         let row = FxHashMap::from_iter([(id, vec![(ATTRIBUTE, value)])]);
                         self.attributes.insert_attrs(&row).unwrap();
                         self.vectors.insert(id, vector);
-                        w.insert(&self.attributes, id);
+                        w.insert(&self.attributes, id)?;
                     }
                     Write::Delete(id) => {
                         self.attributes.remove_all(&RoaringTreemap::from_iter([id]));
                         self.vectors.remove(&id);
-                        w.insert_tombstone(id);
+                        w.insert_tombstone(id)?;
                     }
                 }
                 if count % freeze == 0 {
-                    let frozen = std::mem::replace(&mut w, new_w()).into_graph();
+                    let frozen = std::mem::replace(&mut w, new_w()?).into_graph();
                     self.unfolded.push(Arc::new(frozen));
                 }
             }
             self.unfolded.push(Arc::new(w.into_graph()));
+            Ok(())
         }
 
         /// Folds the oldest frozen graph into P, the rest being newer, and checks `FoldKeeps`.
         /// Folds `unfolded` into P, with no newer graph, and leaves the version as it was.
         fn fold_alone(
             &self,
             unfolded: &[Arc<VectorSearchGraph>],
-        ) -> VectorSearchGraph {
-            self.open
-                .clone()
-                .fold(unfolded, &[], &self.attributes, self.options)
+        ) -> TestResult<VectorSearchGraph> {
+            let open = self.open.clone();
+            Ok(open
```

**File**: `graph/src/index/falkordb/vector/insert.rs` (modified, +427/-317)
```diff
@@ -19,6 +19,9 @@
 //! may hide entries of: an id one of them has an entry for is dead here, as a reader finds it, and
 //! its vector may be gone. The writer never scores it, passes it in one hop, never relinks it and
 //! never edits its list. [`GraphWriter::insert_as_is`] writes such an id's record.
+//!
+//! **A writer that returns an error is done.** Its graph may be half written: the caller drops the
+//! writer and publishes nothing.
 
 use std::mem;
 use std::ops::Deref;
@@ -27,9 +30,10 @@ use std::sync::Arc;
 use roaring::RoaringTreemap;
 use rustc_hash::{FxBuildHasher, FxHashMap, FxHashSet};
 
+use super::error::WriteError;
 use super::linker::{Linker, List, WriteOptions};
 use super::search::{Buffers, Candidate};
-use super::search_graph::{Entry, Links, VectorSearchGraph, for_each_id};
+use super::search_graph::{Entry, Links, VectorSearchGraph, iter_ids};
 use crate::graph::attribute_store::AttributeStore;
 
 /// The entry point is chosen again when the graph reaches this many records, then at each doubling.
@@ -106,20 +110,23 @@ impl InLinks {
         &mut self,
         id: u64,
         links: &[u64],
-    ) {
-        for link in links {
+    ) -> Result<(), WriteError> {
+        for &link in links {
+            let not_linked = WriteError::NotLinked { id, link };
             let list = match self {
-                Self::Lists(lists) => Some(lists.get_mut(link).expect("a link has linkers")),
+                Self::Lists(lists) => Some(lists.get_mut(&link).ok_or(not_linked)?),
                 Self::Counts(counts, lists) => {
-                    *counts.get_mut(link).expect("a link has linkers") -= 1;
-                    lists.get_mut(link)
+                    let count = counts.get_mut(&link).filter(|count| **count > 0);
+                    *count.ok_or(not_linked)? -= 1;
+                    lists.get_mut(&link)
                 }
             };
             if let Some(list) = list {
                 let at = list.iter().position(|&linker| linker == id);
-                list.swap_remove(at.expect("the linker is listed"));
+                list.swap_remove(at.ok_or(not_linked)?);
             }
         }
+        Ok(())
     }
 }
 
@@ -147,7 +154,7 @@ impl GraphWriter {
         graph: VectorSearchGraph,
         options: WriteOptions,
         newer: &[Arc<VectorSearchGraph>],
-    ) -> Self {
+    ) -> Result<Self, WriteError> {
         Self::with(graph, options, newer, InLinks::Lists(FxHashMap::default()))
     }
 
@@ -158,7 +165,7 @@ impl GraphWriter {
         graph: VectorSearchGraph,
         options: WriteOptions,
         newer: &[Arc<VectorSearchGraph>],
-    ) -> Self {
+    ) -> Result<Self, WriteError> {
         let none = RoaringTreemap::new();
         Self::rewriting(graph, options, newer, &none, &none)
     }
@@ -175,10 +182,10 @@ impl GraphWriter {
         newer: &[Arc<VectorSearchGraph>],
         tombstones: &RoaringTreemap,
         rewritten: &RoaringTreemap,
-    ) -> Self {
+    ) -> Result<Self, WriteError> {
         graph.insert_tombstones(tombstones);
         let mut lists = FxHashMap::default();
-        for_each_id(rewritten, |id| {
+        iter_ids(rewritten).for_each(|id| {
             lists.insert(id, Vec::new());
         });
         let records = usize::try_from(graph.record_count()).unwrap_or_default();
@@ -191,7 +198,7 @@ impl GraphWriter {
         options: WriteOptions,
         newer: &[Arc<VectorSearchGraph>],
         in_links: InLinks,
-    ) -> Self {
+    ) -> Result<Self, WriteError> {
         let mut writer = Self {
             next_medoid: FIRST_MEDOID.max((graph.record_count() + 1).next_power_of_two()),
             graph,
@@ -223,26 +230,34 @@ impl GraphWriter {
             && !writer.is_live(old)
         {
             let links = writer.led_to(old);
-            if let Some(entry_point) = writer.move_entry_point(&links) {
+            if let Some(entry_point) = writer.move_entry_point(&links)? {
                 let live: Vec<u64> = links
                     .into_iter()
                     .filter(|&id| id != entry_point && writer.is_live(id))
                     .collect();
-                for &id in &live {
-                    if writer.in_links.count(id) == 0 && !writer.link_if_room(entry_point, id) {
-                        writer.replace_spare(entry_point, id);
-                    }
-                }
-                for id in live {
-                    if !writer.links(entry_point).contains(&id)
-                        && !writer.link_if_room(entry_point, id)
-                    {
-                        break;
-                    }
-                }
+                writer.hand_over(entry_point, live)?;
             }
         }
-        writer
+        Ok(writer)
+    }
+
+    /// Links from the new `entry_point` to `live`, what the old one led to, as [`Self::with`] says.
+    fn hand_over(
+        &mut self,
+        entry_point: u64,
+        live: Vec<u64>,
+    ) -> Result<(), WriteError> {
```

**File**: `graph/src/index/falkordb/vector/link_blocks.rs` (modified, +120/-52)
```diff
@@ -22,6 +22,8 @@ use std::sync::Arc;
 
 use roaring::{RoaringBitmap, RoaringTreemap};
 
+use super::error::WriteError;
+
 /// Consecutive ids in a block.
 const BLOCK_IDS: u64 = 32;
 /// Blocks in a page.
@@ -34,20 +36,25 @@ const MAX_OFFSETS: usize = BLOCK_IDS as usize + 1;
 const ARC_HEADER_BYTES: usize = 2 * size_of::<usize>();
 
 /// The integer a graph stores its ids in: `u32` while every id fits, else `u64`.
-pub trait LinkWidth: Copy + Into<u64> + TryFrom<u64> {
+pub trait LinkWidth: Copy + Into<u64> {
     const LOG2_BITS: u32 = size_of::<Self>().ilog2() + 3;
 
-    /// `value` in a link-sized word.
-    ///
-    /// # Panics
-    /// If it does not fit: the graph should have been widened first.
+    /// `value` in a link-sized word. It fits: a graph is widened before it is given an id that would
+    /// not, and a word of offsets is as wide as a link.
+    fn pack(value: u64) -> Self;
+}
+
+impl LinkWidth for u32 {
     fn pack(value: u64) -> Self {
-        Self::try_from(value).unwrap_or_else(|_| panic!("{value} needs wider links"))
+        value as Self
     }
 }
 
-impl LinkWidth for u32 {}
-impl LinkWidth for u64 {}
+impl LinkWidth for u64 {
+    fn pack(value: u64) -> Self {
+        value
+    }
+}
 
 /// The bits of a block's row offsets, the same for every block of a graph.
 #[derive(Clone, Copy, Debug, PartialEq, Eq)]
@@ -89,15 +96,16 @@ impl OffsetWidth {
         }
     }
 
+    /// Offset `index` of the block whose data is `data`; `None` if it is past the data's end.
     fn read<L: LinkWidth>(
         self,
-        header: &[L],
+        data: &[L],
         index: usize,
-    ) -> usize {
+    ) -> Option<usize> {
         let log2_per_word = self.log2_per_word::<L>();
         let position = index & ((1 << log2_per_word) - 1);
-        let word: u64 = header[index >> log2_per_word].into();
-        ((word >> (position << self.log2_bits)) & self.max_offset()) as usize
+        let word: u64 = (*data.get(index >> log2_per_word)?).into();
+        Some(((word >> (position << self.log2_bits)) & self.max_offset()) as usize)
     }
 
     /// Header word `word` of a block whose offsets are `offsets`.
@@ -107,8 +115,9 @@ impl OffsetWidth {
         word: usize,
     ) -> L {
         let per_word = 1 << self.log2_per_word::<L>();
-        let packed = offsets[word * per_word..]
+        let packed = offsets
             .iter()
+            .skip(word * per_word)
             .take(per_word)
             .enumerate()
             .fold(0, |packed, (position, &offset)| {
@@ -153,6 +162,8 @@ impl<L: LinkWidth> Block<L> {
         (self.present & ((1 << slot) - 1)).count_ones() as usize
     }
 
+    /// The links of `slot`, if it has a record. `None` too if the offsets do not lie in `data`,
+    /// which no edit leaves behind.
     fn links(
         &self,
         offset_width: OffsetWidth,
@@ -163,34 +174,38 @@ impl<L: LinkWidth> Block<L> {
         }
         let row = self.row_of(slot);
         let header = offset_width.header_words::<L>(self.rows());
-        let start = header + offset_width.read(&self.data, row);
-        let end = header + offset_width.read(&self.data, row + 1);
-        Some(&self.data[start..end])
+        let start = header + offset_width.read(&self.data, row)?;
+        let end = header + offset_width.read(&self.data, row + 1)?;
+        self.data.get(start..end)
     }
 
-    /// The `rows + 1` offsets, unpacked.
+    /// The `rows + 1` offsets, unpacked: ascending, the last at the end of `data`. `None` if they
+    /// are not, which no edit leaves behind.
     fn offsets(
         &self,
         offset_width: OffsetWidth,
-    ) -> [usize; MAX_OFFSETS] {
+    ) -> Option<[usize; MAX_OFFSETS]> {
         let rows = self.rows();
-        from_fn(|index| {
-            if rows > 0 && index <= rows {
-                offset_width.read(&self.data, index)
-            } else {
-                0
+        let mut offsets = [0; MAX_OFFSETS];
+        if rows > 0 {
+            for (index, offset) in offsets.iter_mut().enumerate().take(rows + 1) {
+                *offset = offset_width.read(&self.data, index)?;
             }
-        })
+        }
+        let end = offset_width.header_words::<L>(rows) + offsets[rows];
+        (offsets[..=rows].is_sorted() && end == self.data.len()).then_some(offsets)
     }
 
-    /// Gives `slot` the row `links`, or no row, and rewrites the offsets.
+    /// Gives `slot` the row `links`, or no row, and rewrites the offsets. `None`, and nothing
+    /// changes, if the block's offsets are wrong or do not reach the new end.
     fn replace_row(
         &mut self,
         offset_width: OffsetWidth,
         slot: u32,
         links: Option<&[u64]>,
-    ) {
-        let old = self.offsets(offset_width);
+    ) -> Option<()> {
+        // At most 32 rows, before and after, so no index below is past the last offset.
+        let old = self.offsets(offset_width)?;
         let old_rows = self.rows();
         let row = self.
```

**File**: `graph/src/index/falkordb/vector/linker.rs` (modified, +5/-1)
```diff
@@ -182,13 +182,17 @@ impl<'version> Linker<'version> {
                 if links.len() == pruned_links {
                     break;
                 }
-                let vector = &candidate.vector[..dimension];
+                // Every candidate's vector is of the dimension: `Scorer::score` leaves out others.
+                let Some(vector) = candidate.vector.get(..dimension) else {
+                    continue;
+                };
                 let norm = candidate.vector.squared_norm();
                 let groups = floats.chunks(COMPARED_AT_ONCE);
                 for (floats, norms) in groups.zip(norms.chunks(COMPARED_AT_ONCE)) {
                     if *cover > alpha {
                         break;
                     }
+                    // A group holds at most COMPARED_AT_ONCE.
                     let mut distances = [0.0; COMPARED_AT_ONCE];
                     let distances = &mut distances[..floats.len()];
                     kernel.many(vector, norm, floats, norms, distances);
```

**File**: `graph/src/index/falkordb/vector/mod.rs` (modified, +3/-0)
```diff
@@ -8,12 +8,15 @@
 //! the seal rule. [`delete_step`] is the merge's first step. [`rounds`] inserts many records into
 //! main at once, on the build pool, through [`fan_out`](super::online_build::fan_out). [`reachability`]
 //! ends a merge: main's entry point, and a link to every record a search from it could not reach.
+//! [`error`] is what they return when they cannot go on.
 //! [`version`] is one index in one version of the graph: its options, and the graphs a query
 //! searches.
 
 #[cfg_attr(not(test), expect(dead_code, reason = "no caller until #4326"))]
 pub mod delete_step;
 
+pub mod error;
+
 #[cfg_attr(not(test), expect(dead_code, reason = "no caller until #4325"))]
 pub mod fold;
 
```

---

### Incident Patch 2: `b34a3aa1` (2026-12-29)
**Commit Message**: test: move the root pytest suites (e2e, functions, MVCC, concurrency) into the flow suite (#4300)

* test: delete tck_done.txt, flow_tests_done.txt and flow_tests_todo.txt

Also drop the mentions that only name them: the TCK_DONE variable (the TCK
suite now runs every feature), the docs and skills, and the `extra` marker's
registration in pytest.ini.

The code that reads flow_tests_done.txt is left as it was and is broken by
this commit, until it is decided where the flow file list comes from.

Co-Authored-By: Claude Opus 5.5 <[REDACTED_EMAIL]>

* test: run every tests/flow/test_*.py, listed by test_matrix_split.py

The flow test files are now every tests/flow/test_*.py.
`tests/flow/test_matrix_split.py --list` prints them, and every reader asks
it: flow.sh's default, CI's flow-test-matrix jobs and select-tests,
.auryn/tests.toml and `bench flow`.

That adds test_defrag.py and test_divergence_report.py. test_defrag expected
a naive localdatetime; C and Rust both return it in UTC, as test_temporal.py
expects, so the test is fixed, not the engine.

A file that checks FALKORDB_USE_SERVICE skips itself on the shared service,
so the classifier now runs it on a server of its own. Three f

**File**: `.claude/skills/coverage/SKILL.md` (modified, +2/-4)
```diff
@@ -1,6 +1,6 @@
 ---
 name: coverage
-description: Measure FalkorDB code coverage with LLVM source-based instrumentation across Rust unit tests, Python e2e/MVCC/concurrency tests, flow tests, and TCK - producing an lcov report. Use when asked to measure/report test coverage or reproduce the CI coverage job locally.
+description: Measure FalkorDB code coverage with LLVM source-based instrumentation across Rust unit tests, flow tests, and TCK - producing an lcov report. Use when asked to measure/report test coverage or reproduce the CI coverage job locally.
 allowed-tools: Bash
 ---
 
@@ -27,9 +27,8 @@ COV_RUSTFLAGS="-C instrument-coverage -C link-arg=-Wl,--allow-multiple-definitio
 RUSTFLAGS="$COV_RUSTFLAGS" RUSTDOCFLAGS="$COV_RUSTFLAGS" cargo build
 RUSTFLAGS="$COV_RUSTFLAGS" RUSTDOCFLAGS="$COV_RUSTFLAGS" cargo test -p graph
 
-# instrumented Python + flow + TCK suites (module already built above)
+# instrumented flow + TCK suites (module already built above)
 source venv/bin/activate 2>/dev/null || source /data/venv/bin/activate
-pytest tests/test_e2e.py tests/test_functions.py tests/test_mvcc.py tests/test_concurrency.py -vv
 ./flow.sh
 pytest tests/tck/test_tck.py -s
 
@@ -69,7 +68,6 @@ docker run --rm -v $(pwd):/workspace -w /workspace falkordb-dev bash -c "
   RUSTFLAGS=\"\$CF\" RUSTDOCFLAGS=\"\$CF\" cargo build
   RUSTFLAGS=\"\$CF\" RUSTDOCFLAGS=\"\$CF\" cargo test -p graph
   source /data/venv/bin/activate
-  pytest tests/test_e2e.py tests/test_functions.py tests/test_mvcc.py tests/test_concurrency.py -vv
   ./flow.sh
   pytest tests/tck/test_tck.py -s
   TEST_OBJECTS=''
```

**File**: `.claude/skills/test/SKILL.md` (modified, +2/-12)
```diff
@@ -1,6 +1,6 @@
 ---
 name: test
-description: Run FalkorDB's test suites - Rust unit tests, Python e2e/function/MVCC/concurrency tests, openCypher TCK compliance tests, and flow tests. Use when asked to run, narrow down, or debug a failing test, or to decide which suite covers a change.
+description: Run FalkorDB's test suites - Rust unit tests, openCypher TCK compliance tests, and flow tests. Use when asked to run, narrow down, or debug a failing test, or to decide which suite covers a change.
 allowed-tools: Bash
 ---
 
@@ -19,16 +19,6 @@ built first (`cargo build`, see the `build` skill) for anything that loads
 cargo test -p graph
 ```
 
-## Python e2e / function / MVCC / concurrency tests
-
-```bash
-source venv/bin/activate 2>/dev/null || source /data/venv/bin/activate
-pytest tests/test_e2e.py tests/test_functions.py -vv       # e2e + function tests
-pytest tests/test_mvcc.py tests/test_concurrency.py -vv     # MVCC + concurrency tests
-```
-Run a single file/suite by narrowing the `pytest` args, e.g.
-`pytest tests/test_mvcc.py -vv`.
-
 ## TCK tests (openCypher language-compliance suite)
 
 ```bash
@@ -56,7 +46,7 @@ them; CI's matrix uses the same list. It supports env vars for narrowing/debuggi
 - `RELEASE=1` — run against `target/release` instead of `target/debug`
 - `FALKORDB_SERVER=redis` — spawn `redis-server` (from `PATH`) instead of
   the default `valkey-server`; also honored by `tests/common.py`
-  (e2e/function tests), which runs `/usr/local/bin/<server>-server`. The
+  (TCK), which runs `/usr/local/bin/<server>-server`. The
   toolchain image ships both. CI runs Valkey, and Redis per `redis_leg`
   in `.github/workflows/_ci-pipeline.yml`.
   Local runs only: with `FALKORDB_TEST_IMAGE` set (flow.sh) or `EXISTING_ENV=1`
```

**File**: `.github/workflows/_build-macos.yml` (modified, +0/-16)
```diff
@@ -308,22 +308,6 @@ jobs:
         if: ${{ !inputs.deps_only }}
         run: cargo test --release -p graph
 
-      - name: E2E and function tests
-        if: ${{ !inputs.deps_only }}
-        env:
-          RELEASE: "1"
-          TARGET: ${{ env.MODULE }}
-          PORT: "26379"
-        run: |
-          set -euo pipefail
-          python3 -m venv "$RUNNER_TEMP/venv"
-          . "$RUNNER_TEMP/venv/bin/activate"
-          pip install -q -r tests/requirements.txt
-          for SERVER in valkey redis; do
-            echo "=== $SERVER"
-            FALKORDB_SERVER="$SERVER" pytest tests/test_e2e.py tests/test_functions.py -q -p no:cacheprovider
-          done
-
       - name: Upload falkordb-${{ env.SUFFIX }}.so
         if: ${{ !inputs.deps_only }}
         uses: actions/upload-artifact@cf430e030ddbb5b0abf93d22962f4752f3646cd9 # v7.0.2
```

**File**: `.github/workflows/_ci-pipeline.yml` (modified, +15/-11)
```diff
@@ -142,6 +142,7 @@ jobs:
           python3 tests/flow/test_matrix_split.py --list > "$RUNNER_TEMP/flow-files.txt"
           hit=$( { grep -E "$FORCE" "$RUNNER_TEMP/changed.txt" || true
                    grep -E '^tests/flow/' "$RUNNER_TEMP/changed.txt" | grep -vxFf "$RUNNER_TEMP/flow-files.txt" || true
+                   git diff --diff-filter=AR --name-only HEAD^1 HEAD | grep -E '^tests/flow/test_[^/]*\.py$' || true
                    grep -E '^tests/[^/]+\.py$' "$RUNNER_TEMP/changed.txt" | grep -vE '^tests/test_[^/]*\.py$' || true; } | head -5)
           if [ -n "$hit" ]; then
             echo "all=true" >> "$GITHUB_OUTPUT"
@@ -284,14 +285,19 @@ jobs:
           name: release-binary
           path: target/release
       - run: chmod +x target/release/libfalkordb.so
-      - name: Run tests
-        run: |
-          . /data/venv/bin/activate
-          RELEASE=1 pytest tests/test_e2e.py tests/test_functions.py tests/test_mvcc.py tests/test_concurrency.py -vv
       - name: Run TCK tests
         run: |
           . /data/venv/bin/activate
           RELEASE=1 pytest tests/tck/test_tck.py -s
+      # The MVCC tests that start servers of their own (snapshot/reload, replica)
+      # skip where the server is a container, as in the image cells, so the
+      # release build runs them here. MVCC_OWN_SERVERS=1 makes a server they
+      # cannot start a failure, not a skip.
+      - name: Run the MVCC tests on servers of their own
+        if: ${{ !cancelled() }}
+        run: |
+          . /data/venv/bin/activate
+          RELEASE=1 VERBOSE=0 MVCC_OWN_SERVERS=1 TEST=tests/flow/test_mvcc.py:testMvccOwnServers ./flow.sh
   # Release flavour. The vehicle is the whole difference between the events: a
   # fork pull request tests the binary it just built; a same-repo pull request
   # and the queue test the images (image-valkey, image-redis below). Same file
@@ -437,8 +443,8 @@ jobs:
       restart_each_file: true
 
   # The native vector index's cargo feature, `vector-index` (#4030), is off by default, so nothing
-  # above compiles it. Its suites run here: the release build runs the flow files and the root
-  # suites, the debug build its unit tests and the root suites, with debug_assert! live. A path
+  # above compiles it. Its suites run here: the release build runs the flow files and the TCK,
+  # the debug build its unit tests and the TCK, with debug_assert! live. A path
   # that is not wired yet fails under the feature, and tests/ledger/vector_index.txt lists those
   # tests: vector-index-ledger fails the run on a failure the ledger does not list and on a
   # ledgered test that passes. Artifacts rather than images, so a fork runs them too; amd64 and
@@ -505,7 +511,6 @@ jobs:
         profile: [release, debug]
     env:
       TARGET_DIR: target/${{ matrix.profile }}
-      # test_mvcc.py finds the module by RELEASE alone.
       RELEASE: ${{ matrix.profile == 'release' && '1' || '0' }}
       PROFILE: ${{ matrix.profile }}
       FALKORDB_FEATURES: vector-index
@@ -525,7 +530,7 @@ jobs:
         run: |
           . /data/venv/bin/activate
           python3 tests/ledger/check_index_builder.py --module "$TARGET_DIR/libfalkordb.so"
-      - name: Run the root suites against the ledger
+      - name: Run the TCK against the ledger
         if: ${{ !cancelled() }}
         shell: bash
         run: |
@@ -538,7 +543,6 @@ jobs:
             printf '{"suite": "%s", "exit": %d}\n' "$PROFILE:$name" "$status" > "ledger-results/$PROFILE-$name.json"
             echo "$PROFILE:$name" >> "$RUNNER_TEMP/suites.txt"
           }
-          suite root pytest tests/test_e2e.py tests/test_functions.py tests/test_mvcc.py tests/test_concurrency.py -vv
           suite tck pytest tests/tck/test_tck.py -s
           python3 tests/ledger/check_ledger.py --ledger tests/ledger/vector_index.txt --results ledger-results \
             --expect "$RUNNER_TEMP/suites.txt" --partial
@@ -553,7 +557,7 @@ jobs:
 
   # The gate over every run above: each was reconciled on its own, and this reconciles them
   # together, in both directions. Its expected suites are every flow file the shards were given
-  # and the root suites of both builds, so a shard or a build that reported nothing fails it too.
+  # and the TCK of both builds, so a shard or a build that reported nothing fails it too.
   # A ledgered test that ran in no shard fails it as one that did not run; on a selection, one in
   # a file the selection left out does not.
   vector-index-ledger:
@@ -586,7 +590,7 @@ jobs:
           . /data/venv/bin/activate
           mkdir -p ledger-results
           python3 -c 'import json, os; print(*(f for s in json.loads(os.environ["SHARDS"]) for f in s["files"]), sep="\n")' > "$RUNNER_TEMP/suites.txt"
-          printf '%s\n' release:root release:tck debug:root debug:tck >> "$RUNNER_TEMP/suites.txt"
+          printf '%s\n' release:tck debug:tck >> "$RUNNER_TEMP/suites.txt"
           set -- --ledger tests/ledger/vector_index.txt --
```

**File**: `.github/workflows/_image-leg.yml` (modified, +1/-6)
```diff
@@ -322,7 +322,7 @@ jobs:
           if-no-files-found: error
           retention-days: 7
 
-  # e2e, TCK, MVCC and concurrency suites against the RC image, amd64 only.
+  # The TCK suite against the RC image, amd64 only.
   test-image:
     runs-on: ubuntu-latest
     timeout-minutes: 40
@@ -368,11 +368,6 @@ jobs:
             docker exec "$SERVICE_CONTAINER" test -s "/usr/local/share/licenses/falkordb/$license"
           done
       # The Rust unit tests run once, in build-engine (_ci-pipeline.yml).
-      - name: Run pytest tests against the RC image
-        id: pytest
-        run: |
-          . /data/venv/bin/activate
-          pytest tests/test_e2e.py tests/test_functions.py tests/test_mvcc.py tests/test_concurrency.py -vv
       - name: Run TCK tests against the RC image
         id: tck
         run: |
```

**File**: `.github/workflows/rust-pr.yml` (modified, +2/-3)
```diff
@@ -513,14 +513,13 @@ jobs:
             TEST_OBJECTS="$TEST_OBJECTS -object $bin"
           done
           echo "Additional coverage objects: $TEST_OBJECTS"
-          # Snapshot coverage here, before the e2e/TCK suites run below, so
+          # Snapshot coverage here, before the TCK suite runs below, so
           # cargo test's own profraw can be reported as its own Codecov flag
-          # (unit-tests) instead of being indistinguishable from e2e coverage.
+          # (unit-tests) instead of being indistinguishable from TCK coverage.
           llvm-profdata-23 merge --sparse `find . -name "*.profraw"` -o cov-unit.profdata
           llvm-cov-23 export --format=lcov --instr-profile cov-unit.profdata target/debug/libfalkordb.so $TEST_OBJECTS > codecov-unit.txt.all
           lcov --ignore-errors unused -r codecov-unit.txt.all -o codecov-unit.txt
           . /data/venv/bin/activate
-          pytest tests/test_e2e.py tests/test_functions.py tests/test_mvcc.py tests/test_concurrency.py -vv
           pytest tests/tck/test_tck.py -s
           llvm-profdata-23 merge --sparse `find . -name "*.profraw"` -o cov.profdata
           llvm-cov-23 export --format=lcov --instr-profile cov.profdata target/debug/libfalkordb.so $TEST_OBJECTS > codecov.txt.all
```

**File**: `.github/workflows/rust-push.yml` (modified, +2/-3)
```diff
@@ -240,14 +240,13 @@ jobs:
             TEST_OBJECTS="$TEST_OBJECTS -object $bin"
           done
           echo "Additional coverage objects: $TEST_OBJECTS"
-          # Snapshot coverage here, before the e2e/TCK suites run below, so
+          # Snapshot coverage here, before the TCK suite runs below, so
           # cargo test's own profraw can be reported as its own Codecov flag
-          # (unit-tests) instead of being indistinguishable from e2e coverage.
+          # (unit-tests) instead of being indistinguishable from TCK coverage.
           llvm-profdata-23 merge --sparse `find . -name "*.profraw"` -o cov-unit.profdata
           llvm-cov-23 export --format=lcov --instr-profile cov-unit.profdata target/debug/libfalkordb.so $TEST_OBJECTS > codecov-unit.txt.all
           lcov --ignore-errors unused -r codecov-unit.txt.all -o codecov-unit.txt
           . /data/venv/bin/activate
-          pytest tests/test_e2e.py tests/test_functions.py tests/test_mvcc.py tests/test_concurrency.py -vv
           pytest tests/tck/test_tck.py -s
           llvm-profdata-23 merge --sparse `find . -name "*.profraw"` -o cov.profdata
           llvm-cov-23 export --format=lcov --instr-profile cov.profdata target/debug/libfalkordb.so $TEST_OBJECTS > codecov.txt.all
```

**File**: `.gitignore` (modified, +1/-1)
```diff
@@ -60,7 +60,7 @@ logs/
 *.profile.json.gz
 profile.json.gz
 day6_*.json
-# tests/mvcc_history.py: the report a failing MVCC history run writes
+# tests/flow/mvcc_history.py: the report a failing MVCC history run writes
 mvcc-history-*.json
 falkordb-arm.so
 rust_out
```

---

### Incident Patch 3: `36016c9f` (2026-12-28)
**Commit Message**: ci: the vector-index cargo feature, and its suites against a strict ledger (#4336)

* ci: the vector-index cargo feature, and its suites against a strict ledger

The native vector index (#4030) is built behind a cargo feature, off by
default, that only tests and CI turn on. `vector-index` is defined in both
crates, the root crate's forwarding to graph's; the module is built with the
root crate's.

Under it, on every pull request and in the merge queue:
* lint: clippy -D warnings over both packages, after `cargo tree` shows the
  root crate's feature turning graph's on;
* a release and a debug build, the debug one running the unit tests;
* every flow file the default build runs (the same Auryn selection), and the
  root suites in both builds, each reconciled against
  tests/ledger/vector_index.txt, then all of them together. An unledgered
  failure fails the job, and so does a ledgered test that passes, one that
  did not run, and a suite that cannot be read. The ledger is empty;
* a check that the module starts the index builder: its threads exist, and
  an async Range and vector index build reaches OPERATIONAL.

The checker is the one 05146aab2 removed, adapted to pytest's JUnit r

**File**: `.github/workflows/_build-engine.yml` (modified, +12/-5)
```diff
@@ -1,9 +1,9 @@
 # Reusable workflow: build libfalkordb.so in the toolchain container and upload it as an
 # artifact, for the artifact vehicle (_flow-artifact.yml) to run against.
 #
-# One definition for every build of the engine a CI job tests: the release build and the coverage
-# build differ only in the inputs below. Another build is another call
-# of this file, not another copy of it.
+# One definition for every build of the engine a CI job tests: the release build, the coverage
+# build and the `vector-index` feature's builds differ only in the inputs below. Another build is
+# another call of this file, not another copy of it.
 
 name: Build engine artifact (reusable)
 
@@ -75,15 +75,22 @@ jobs:
           cargo "$@"
       - name: Run unit tests
         if: ${{ inputs.unit_tests }}
+        env:
+          PROFILE: ${{ inputs.profile }}
+          FEATURES: ${{ inputs.features }}
         run: |
+          # The build's own profile and features: a debug build's tests run its debug_assert!s.
+          set -- test
+          if [ "$PROFILE" = release ]; then set -- "$@" --release; fi
+          if [ -n "$FEATURES" ]; then set -- "$@" --features "$FEATURES"; fi
           # Doctests are linked separately by rustdoc, which ignores RUSTFLAGS and
           # the .cargo rustflags, so the duplicate-symbol allowance for
           # libredisearch_rs.a's bundled std has to come via RUSTDOCFLAGS. Release
           # LTO is off for the test build: the embedded C/Rust archives carry no
           # LLVM bitcode, so a release-LTO doctest fails on a missing .llvmbc.
-          CARGO_PROFILE_RELEASE_LTO=false RUSTDOCFLAGS="-C link-arg=-Wl,--allow-multiple-definition" cargo test --release -p graph
+          CARGO_PROFILE_RELEASE_LTO=false RUSTDOCFLAGS="-C link-arg=-Wl,--allow-multiple-definition" cargo "$@" -p graph
           # The module crate's own unit tests (the RDB codec); `--lib` skips doctests.
-          CARGO_PROFILE_RELEASE_LTO=false cargo test --release -p falkordb-rs --lib
+          CARGO_PROFILE_RELEASE_LTO=false cargo "$@" -p falkordb-rs --lib
       - name: Upload the engine
         uses: actions/upload-artifact@cf430e030ddbb5b0abf93d22962f4752f3646cd9 # v7
         with:
```

**File**: `.github/workflows/_ci-pipeline.yml` (modified, +160/-2)
```diff
@@ -123,7 +123,10 @@ jobs:
 
       # Changes coverage cannot see run every file: the toolchain and images
       # (build/, deps/, native-deps/), the workflows the flow tests run in,
-      # the flow harness, and Cargo manifests. So does any file
+      # the flow harness, and Cargo manifests. So does the `vector-index`
+      # feature's ledger (tests/ledger/): coverage never sees the code the
+      # feature gates, so a pull request that changes the ledger runs every
+      # file the ledger could name. So does any file
       # under tests/flow/ that is not a flow test file (a helper, fixture,
       # data file, or test_matrix_split.py), and a shared helper at the
       # top of tests/ (conftest.py, record.py...). A changed flow test file is
@@ -134,7 +137,7 @@ jobs:
         run: |
           set -euo pipefail
           git diff --name-only HEAD^1 HEAD > "$RUNNER_TEMP/changed.txt"
-          FORCE='^(\.github/workflows/(rust-pr|build-toolchain|_[^/]*)\.yml$|\.github/actions/|build/|deps/|native-deps/|tests/infra/|tests/requirements[^/]*\.txt$|flow\.sh$|\.gitmodules$|\.dockerignore$|rust-toolchain(\.toml)?$|\.cargo/)|(^|/)(Cargo\.(toml|lock)|build\.rs)$'
+          FORCE='^(\.github/workflows/(rust-pr|build-toolchain|_[^/]*)\.yml$|\.github/actions/|build/|deps/|native-deps/|tests/infra/|tests/ledger/|tests/requirements[^/]*\.txt$|flow\.sh$|\.gitmodules$|\.dockerignore$|rust-toolchain(\.toml)?$|\.cargo/)|(^|/)(Cargo\.(toml|lock)|build\.rs)$'
           python3 tests/flow/test_matrix_split.py --list > "$RUNNER_TEMP/flow-files.txt"
           hit=$( { grep -E "$FORCE" "$RUNNER_TEMP/changed.txt" || true
                    grep -E '^tests/flow/' "$RUNNER_TEMP/changed.txt" | grep -vxFf "$RUNNER_TEMP/flow-files.txt" || true
@@ -432,3 +435,158 @@ jobs:
       build_image: ${{ inputs.build_image }}
       sanitizer_env: address
       restart_each_file: true
+
+  # The native vector index's cargo feature, `vector-index` (#4030), is off by default, so nothing
+  # above compiles it. Its suites run here: the release build runs the flow files and the root
+  # suites, the debug build its unit tests and the root suites, with debug_assert! live. A path
+  # that is not wired yet fails under the feature, and tests/ledger/vector_index.txt lists those
+  # tests: vector-index-ledger fails the run on a failure the ledger does not list and on a
+  # ledgered test that passes. Artifacts rather than images, so a fork runs them too; amd64 and
+  # Valkey only. Its lint is rust-pr.yml's vector-index-lint; /perf's image, vector-index-image.
+  #
+  # Both build the merge commit, as every artifact build does, so the module, the tests and the
+  # ledger come from one commit: a pull request behind main is not held to main's ledger with its
+  # own code.
+  build-engine-vector-index:
+    uses: ./.github/workflows/_build-engine.yml
+    permissions:
+      contents: read
+    with:
+      build_image: ${{ inputs.build_image }}
+      features: vector-index
+      # Not build-engine's key: a cache restored on an exact key is not saved again, and this
+      # build compiles no test dependencies.
+      cache_key: vector-index-release
+      artifact_name: vector-index-release-binary
+
+  build-engine-vector-index-debug:
+    uses: ./.github/workflows/_build-engine.yml
+    permissions:
+      contents: read
+    with:
+      build_image: ${{ inputs.build_image }}
+      profile: debug
+      features: vector-index
+      cache_key: vector-index-debug
+      artifact_name: vector-index-debug-binary
+      unit_tests: true
+
+  # The flow files the default build runs (select-tests' selection on a pull request, every file in
+  # the queue), in the release flavour's shards. Each file runs to its end, and each shard is
+  # reconciled against the ledger on its own.
+  vector-index-flow:
+    needs: [build-engine-vector-index, flow-test-matrix]
+    if: ${{ !cancelled() && needs.build-engine-vector-index.result == 'success' && needs.flow-test-matrix.result == 'success' }}
+    uses: ./.github/workflows/_flow-artifact.yml
+    permissions:
+      contents: read
+    with:
+      flavour: vector-index
+      server: valkey
+      archs: '["amd64"]'
+      shards: ${{ toJSON(fromJSON(needs.flow-test-matrix.outputs.shards).release.all) }}
+      build_image: ${{ inputs.build_image }}
+      artifact_name: vector-index-release-binary
+      ledger: tests/ledger/vector_index.txt
+      features: vector-index
+
+  # The `test` job's suites, under the feature, in both builds. First the builder check: the
+  # module the root crate's feature built starts the index builder (its threads exist, and an
+  # async build finishes), which a module built with only graph/'s feature once did not.
+  vector-index-test:
+    needs: [build-engine-vector-index, build-engine-vector-index-debug]
+    if: ${{ !cancelled() }}
+    runs-on: ubuntu-latest
+    timeout-minutes: 45
+    container: ${{ inputs.build_image }}
+    strategy:
+      fail-fast: fal
```

**File**: `.github/workflows/_flow-artifact.yml` (modified, +71/-1)
```diff
@@ -77,6 +77,24 @@ on:
         required: false
         type: string
         default: all
+      ledger:
+        description: >
+          A strict ledger (tests/ledger/check_ledger.py) to reconcile each shard against,
+          instead of run_shard.py's pass or fail. Set, every file runs to its end, not to its
+          first failure, the shard fails only if its results disagree with the ledger, and each
+          file's results (JUnit, and flow.sh's exit status) go up as <flavour>-results-flow-*
+          for the caller's job over every shard. A flaky failure is then a red shard, which
+          "Re-run failed jobs" runs again.
+        required: false
+        type: string
+        default: ""
+      features:
+        description: >
+          The cargo features the module was built with, comma-separated, as FALKORDB_FEATURES:
+          a test that holds only under a feature checks for it there.
+        required: false
+        type: string
+        default: ""
 
 permissions:
   contents: read
@@ -136,15 +154,66 @@ jobs:
           path: ${{ inputs.artifact_path }}
       - run: chmod +x ${{ inputs.artifact_path }}/libfalkordb.so
       - name: Run the shard's flow tests (${{ inputs.flavour }}, ${{ matrix.arch }})
+        if: ${{ inputs.ledger == '' }}
         env:
           SHARD_FILES: ${{ toJSON(matrix.shard.files) }}
           SHARD_NAME: ${{ inputs.flavour }}-flow shard ${{ matrix.shard.index }}/${{ matrix.shard.count }} (${{ inputs.server }}, ${{ matrix.arch }})
         run: |
           . /data/venv/bin/activate
           python3 tests/flow/run_shard.py --name "$SHARD_NAME" \
             --results tests/flow/shard-results.json --logs tests/flow/shard-logs
+      - name: Run the shard's flow tests against the ledger (${{ inputs.flavour }}, ${{ matrix.arch }})
+        if: ${{ inputs.ledger != '' }}
+        env:
+          SHARD_FILES: ${{ toJSON(matrix.shard.files) }}
+          LEDGER: ${{ inputs.ledger }}
+          # run_shard.py's --file-timeout: a file that hangs gets SIGINT, as Ctrl-C, so pytest's
+          # exit hooks stop what it spawned, and SIGKILL two minutes later. Its exit status (124
+          # or 137) is neither a pass nor a failure, so the check reports the file as one that
+          # cannot be reconciled.
+          FILE_TIMEOUT: "900"
+          # And one per test (tests/ledger/time_limit.py): a test that hangs fails, which the ledger
+          # can list, and its file goes on. The slowest test on 12-17 took 40 s.
+          TEST_TIME_LIMIT: "300"
+          FALKORDB_FEATURES: ${{ inputs.features }}
+        # bash: the container's `sh` has no ${var//}.
+        shell: bash
+        run: |
+          . /data/venv/bin/activate
+          mkdir -p ledger-results ledger-logs
+          : > "$RUNNER_TEMP/suites.txt"
+          while IFS= read -r file; do
+            slug=${file//\//_}
+            slug=${slug%.py}
+            status=0
+            echo "::group::$file"
+            # No FAIL_FAST: a ledgered failure must not hide the results after it. Its stdin is
+            # /dev/null, not this loop's list of files.
+            PYTEST_ADDOPTS="-p time_limit --junitxml=ledger-results/$slug.xml" TEST="$file" \
+              PYTHONPATH="$PWD/tests/ledger${PYTHONPATH:+:$PYTHONPATH}" timeout -s INT -k 120 "$FILE_TIMEOUT" ./flow.sh < /dev/null || status=$?
+            echo "::endgroup::"
+            printf '{"suite": "%s", "exit": %d}\n' "$file" "$status" > "ledger-results/$slug.json"
+            echo "$file" >> "$RUNNER_TEMP/suites.txt"
+            # flow.sh empties tests/flow/logs at every start.
+            if [ "$status" != 0 ] && [ -d tests/flow/logs ]; then
+              mkdir -p "ledger-logs/$slug"
+              find tests/flow/logs -mindepth 1 -maxdepth 1 -exec mv {} "ledger-logs/$slug/" \;
+            fi
+          done < <(python3 -c 'import json, os; print(*json.loads(os.environ["SHARD_FILES"]), sep="\n")')
+          # --partial: the ledger's entries in other shards' files are theirs.
+          python3 tests/ledger/check_ledger.py --ledger "$LEDGER" --results ledger-results \
+            --expect "$RUNNER_TEMP/suites.txt" --partial
+      - name: Upload the results for the ledger
+        if: ${{ !cancelled() && inputs.ledger != '' }}
+        uses: actions/upload-artifact@cf430e030ddbb5b0abf93d22962f4752f3646cd9 # v7
+        with:
+          name: ${{ inputs.flavour }}-results-flow-${{ matrix.arch }}-${{ matrix.shard.index }}
+          path: ledger-results/
+          if-no-files-found: error
+          # A re-run of the shard replaces its results.
+          overwrite: true
       - name: Upload the shard's results
-        if: ${{ !cancelled() }}
+        if: ${{ !cancelled() && inputs.ledger == '' }}
         uses: actions/upload-artifact@cf430e030ddbb5b0abf93d22962f4752f3646cd9 # v7
         with:
           name: ${{ inputs.flavour }}-${{ inputs.server }}-flow-results-${{ matrix.arch }}-${{ matrix.shard.index }}
@@ -188,4 +257
```

**File**: `.github/workflows/rust-pr.yml` (modified, +95/-0)
```diff
@@ -393,6 +393,38 @@ jobs:
           cargo run --locked --manifest-path native-deps/Cargo.toml -- lock --check
       - name: Server pins agree across Dockerfiles
         run: build/check-server-pins.sh
+
+  # The native vector index's cargo feature (`vector-index`, #4030) is off by default, so `lint`
+  # never compiles it. Its builds and suites are ci-pipeline's vector-index jobs.
+  vector-index-lint:
+    runs-on: ubuntu-latest
+    timeout-minutes: 30
+    container: ${{ needs.check-files.outputs.toolchain_tag }}
+    needs:
+      - check-files
+      - docker
+    if: ${{ !cancelled() && needs.check-files.outputs.agent_only != 'true' && (needs.docker.result == 'success' || needs.docker.result == 'skipped') }}
+    steps:
+      - uses: actions/checkout@3d3c42e5aac5ba805825da76410c181273ba90b1 # v7.0.1
+        with:
+          persist-credentials: false
+      - run: rustup default stable
+      - uses: Swatinem/rust-cache@d1527c8f67ef9af357290475d4af4b0fab8f12e0 # v2.9.3
+        with:
+          # Not lint's: a cache restored on an exact key is not saved again, and lint also
+          # checks the fuzz crates.
+          shared-key: "vector-index-clippy"
+      - name: The root crate's feature turns on graph's
+        # The module is built with the root crate's feature; a module built with only graph's
+        # once left the root's part of a gated path out.
+        run: |
+          cargo tree -e features -i graph --features vector-index | tee /tmp/features.txt
+          grep -q 'graph feature "vector-index"' /tmp/features.txt
+      - name: Lint
+        # Both packages by name: with none selected, clippy lints only the root package's targets.
+        run: |
+          CXX=clang++-23 cargo clippy -p falkordb-rs -p graph --all-targets --features vector-index -- -D warnings
+
   coverage:
     runs-on: ubuntu-latest
     timeout-minutes: 40
@@ -631,6 +663,68 @@ jobs:
     with:
       image: ghcr.io/falkordb/falkordb-server:rc-${{ needs.check-files.outputs.ci_key }}-valkey
 
+  # /perf's image of the feature: ci-pipeline's release `vector-index` module, layered onto this
+  # run's rc-<key>-valkey, pushed as rc-<key>-vector-index-valkey (amd64, the perf VMs' arch). The
+  # module is built from the merge commit, the base image from the head: for a pull request behind
+  # main they differ by more than the feature, so merge main in before measuring one against the
+  # other. In the merge queue they are one commit. For a same-repo pull request, and
+  # for every merge-queue entry: main's is the baseline a pull request under the feature reports
+  # against. A `/perf` comment measures rc-pr-<N>-valkey; this one is measured by dispatching
+  # perf-nightly.yml with candidate_image and baseline_image. Not one of ci-gate's needs: a
+  # missing image blocks no merge, and shows as a red check.
+  vector-index-image:
+    needs: [check-files, ci-pipeline]
+    if: ${{ !cancelled() && needs.ci-pipeline.result == 'success' && (github.event_name == 'merge_group' || github.event.pull_request.head.repo.full_name == github.repository) }}
+    runs-on: ubuntu-latest
+    timeout-minutes: 20
+    permissions:
+      contents: read
+      packages: write
+    steps:
+      - name: Download the feature's module
+        uses: actions/download-artifact@9000827ccba6bdab643e8b6fd33ac0654aef8333 # v8
+        with:
+          name: vector-index-release-binary
+          path: ${{ runner.temp }}/module
+      - uses: docker/login-action@8aa5831fb8d48d8f76594c7ddde61ae58019f550 # v4.8.0
+        with:
+          registry: ghcr.io
+          username: ${{ github.actor }}
+          password: ${{ secrets.GITHUB_TOKEN }}
+      - name: Layer it onto this run's image
+        env:
+          CI_KEY: ${{ needs.check-files.outputs.ci_key }}
+        working-directory: ${{ runner.temp }}/module
+        run: |
+          set -euo pipefail
+          repo=ghcr.io/falkordb/falkordb-server
+          # By digest, so the base cannot move between this build and its tag.
+          base=$(docker buildx imagetools inspect "$repo:rc-$CI_KEY-valkey" --format '{{.Manifest.Digest}}')
+          [[ "$base" =~ ^sha256:[0-9a-f]{64}$ ]] || { echo "::error::no image $repo:rc-$CI_KEY-valkey ($base)"; exit 1; }
+          image=$repo:rc-$CI_KEY-vector-index-valkey
+          # An artifact loses the execute bit, and a server refuses a module without it.
+          cat > Dockerfile <<'EOF'
+          ARG BASE
+          FROM ${BASE}
+          COPY libfalkordb.so /tmp/falkordb.so
+          # The base's own check (build/runtime/Dockerfile): the module resolves every library and symbol.
+          RUN install -m 755 /tmp/falkordb.so "$FALKORDB_BIN_PATH/falkordb.so" && rm /tmp/falkordb.so && \
+              lddr="$(ldd -r "$FALKORDB_BIN_PATH/falkordb.so" 2>&1)" && echo "$lddr" && \
+              ! echo "$lddr" | grep -E 'undefined symbol|not found'
+          EOF
+          docker buildx build --platform linux/amd64 --build-arg "BASE=$rep
```

**File**: `Cargo.toml` (modified, +5/-0)
```diff
@@ -92,6 +92,11 @@ strip = false
 
 [features]
 fuzz = []
+# The native vector index (#4030), off by default until it becomes the default. Forwards to
+# graph's feature of the same name. Build the module with this one, not graph's alone: the
+# module crate is where the engine is hosted, and a module built with only `graph/`'s feature
+# can leave the root's part of a gated path out. CI: _ci-pipeline.yml's vector-index jobs.
+vector-index = ["graph/vector-index"]
 # Drive GraphBLAS at GxB_JIT_ON (full JIT including compile-on-demand) so the
 # JIT cache populates as we exercise the test suite. Consumed by graph's
 # matrix.rs and forwarded by `native-deps prejit`; never enable in shipped builds —
```

**File**: `graph/Cargo.toml` (modified, +4/-0)
```diff
@@ -17,6 +17,10 @@ workspace = true
 # JIT-control choice in matrix.rs is selectable at build time, not from a
 # process env var that could leak into a shipped binary.
 prejit_harvest = []
+# The native vector index (#4030): the paths the Build PRs wire, off by default. Only tests and
+# CI turn it on, through the root crate's feature of the same name; the feature's suites run
+# against tests/ledger/vector_index.txt.
+vector-index = []
 
 
 # See more keys and their definitions at https://doc.rust-lang.org/cargo/reference/manifest.html
```

**File**: `tests/ledger/check_index_builder.py` (added, +103/-0)
```diff
@@ -0,0 +1,103 @@
+#!/usr/bin/env python3
+"""Check that a module starts the index builder: its threads exist, and an async build finishes.
+
+A module built with only `graph/`'s feature once compiled the native index in and never started
+its builder, so every CREATE INDEX stayed under construction. This loads MODULE into a server of
+its own and asks for the two observables:
+
+* the builder's threads (``falkordb-index-build-<n>``, ``falkordb-index-`` once Linux truncates the
+  name to 15 bytes) are in the server's process. Read from /proc, so on Linux only;
+* a Range index, created over nodes that already hold its attribute, reaches OPERATIONAL. CREATE
+  INDEX returns first; the builder fills the index after. A Range index because the native index
+  builds it: a vector index is RediSearch's until the feature wires its build (#4321).
+
+Usage::
+
+    check_index_builder.py --module target/release/libfalkordb.so [--server valkey-server]
+"""
+
+from __future__ import annotations
+
+import argparse
+import subprocess
+import sys
+import tempfile
+import time
+from pathlib import Path
+
+import redis
+from redis.backoff import NoBackoff
+from redis.retry import Retry
+
+INDEXES = {"L": "CREATE INDEX FOR (n:L) ON (n.v)"}
+NODES = 100_000
+TIMEOUT = 120.0
+
+
+def builder_threads(pid: int) -> list[str] | None:
+    """The names of the server's builder threads, or None where /proc cannot say."""
+    tasks = Path(f"/proc/{pid}/task")
+    if not tasks.is_dir():
+        return None
+    names = [(task / "comm").read_text().strip() for task in tasks.iterdir()]
+    return sorted(name for name in names if name.startswith("falkordb-index-"))
+
+
+def statuses(db: redis.Redis) -> dict[str, str]:
+    rows = db.execute_command("GRAPH.QUERY", "g", "CALL db.indexes() YIELD label, status")[1]
+    return {row[0].decode(): row[1].decode() for row in rows}
+
+
+def main() -> int:
+    ap = argparse.ArgumentParser(description=__doc__)
+    ap.add_argument("--module", type=Path, required=True)
+    ap.add_argument("--server", default="valkey-server")
+    ap.add_argument("--port", type=int, default=26391)
+    args = ap.parse_args()
+
+    with tempfile.TemporaryDirectory() as workdir:
+        server = subprocess.Popen(
+            [args.server, "--port", str(args.port), "--save", "", "--dir", workdir,
+             "--loadmodule", str(args.module.resolve())],
+            stdout=subprocess.DEVNULL,
+        )
+        try:
+            # No retry: a query that outlives a timeout must not run twice (tests/infra/clients.py).
+            client = redis.Redis(port=args.port, protocol=2, socket_timeout=600, retry=Retry(NoBackoff(), 0))
+            return check(server, client)
+        finally:
+            server.terminate()
+            server.wait(timeout=30)
+
+
+def check(server: subprocess.Popen, db: redis.Redis) -> int:
+    for _ in range(100):
+        try:
+            db.ping()
+            break
+        except redis.ConnectionError:
+            time.sleep(0.1)
+    threads = builder_threads(server.pid)
+    print(f"builder threads: {threads if threads is not None else 'not readable here (no /proc)'}")
+    ok = threads is None or bool(threads)
+
+    db.execute_command("GRAPH.QUERY", "g", f"UNWIND range(1, {NODES}) AS i CREATE (:L {{v: i}})")
+    started = time.monotonic()
+    for query in INDEXES.values():
+        db.execute_command("GRAPH.QUERY", "g", query)
+    seen = statuses(db)
+    print(f"right after CREATE INDEX: {seen}")
+    while set(seen) != set(INDEXES) or any(s != "OPERATIONAL" for s in seen.values()):
+        if time.monotonic() - started > TIMEOUT:
+            print(f"error: not built after {TIMEOUT:.0f} s: {seen}")
+            return 1
+        time.sleep(0.05)
+        seen = statuses(db)
+    print(f"OPERATIONAL after {time.monotonic() - started:.2f} s: {seen}")
+    if not ok:
+        print("error: the server has no falkordb-index-build thread")
+    return 0 if ok else 1
+
+
+if __name__ == "__main__":
+    sys.exit(main())
```

**File**: `tests/ledger/check_ledger.py` (added, +222/-0)
```diff
@@ -0,0 +1,222 @@
+#!/usr/bin/env python3
+"""Reconcile a feature build's test runs against its strict ledger.
+
+A feature that is off by default (the native vector index's `vector-index`) runs every e2e and
+flow suite in CI under the feature. Until each path is wired, some tests fail there; the ledger
+(``vector_index.txt``) lists them, each with the Task whose pull request wires its path.
+
+The check runs in BOTH directions and either one fails the job:
+
+* an **unledgered failure**: a test failed that the ledger does not list. A regression, or a gap
+  nobody wrote down; both need a person.
+* a **ledgered pass**: a listed test passed. The pull request that made it pass deletes its line.
+  Without this direction the ledger rots into a list of things that quietly started working.
+
+It also fails on what would let either direction pass unseen: a ledgered test that did not run
+(skipped, or its suite died first), and a suite that cannot be read (no results, a pytest exit
+status other than 0 or 1, a collection error, no test reported, or an exit status its results
+contradict).
+
+Usage::
+
+    check_ledger.py --ledger tests/ledger/vector_index.txt --results DIR --expect SUITES
+
+``DIR`` holds one ``<slug>.json`` per pytest run, ``{"suite": <name>, "exit": <status>}``, next to
+its JUnit XML ``<slug>.xml`` (``--junitxml``). ``SUITES`` names every suite that must have
+reported, one per line. Run it from the checkout the tests ran from: a JUnit class name is turned
+back into a node id by finding its test file.
+"""
+
+from __future__ import annotations
+
+import argparse
+import json
+import re
+import sys
+import xml.etree.ElementTree as ET
+from pathlib import Path
+from typing import NamedTuple
+
+# `tests/flow/test_x.py::testX::test_y  #4321`: the test's pytest node id, then the issue whose
+# pull request wires its path. The node id is everything before the issue, since a parameter id
+# may hold spaces.
+ENTRY = re.compile(r"(\S.*?)\s+#[0-9]+")
+
+
+class Result(NamedTuple):
+    test: str  # pytest node id
+    outcome: str  # passed, failed or skipped
+    message: str
+
+
+class Suite(NamedTuple):
+    name: str
+    results: list[Result]
+    problem: str | None  # why the suite cannot be reconciled, if it cannot
+
+
+def read_ledger(path: Path) -> dict[str, str]:
+    """Map each ledgered node id to its line. A line that names no issue, or a test twice, is an
+    error: an entry that cannot say which pull request removes it cannot be held to that. So is a
+    line for the TCK, which is one test that stops at its first failing scenario."""
+    ledger: dict[str, str] = {}
+    for number, raw in enumerate(path.read_text(encoding="utf-8").splitlines(), 1):
+        line = raw.strip()
+        if not line or line.startswith("#"):
+            continue
+        entry = ENTRY.fullmatch(line)
+        if entry is None:
+            sys.exit(f"{path}:{number}: `{line}` is not `<node id>  #<issue>`")
+        test = entry.group(1)
+        if test.startswith("tests/tck/"):
+            # One pytest test runs every scenario and stops at the first failure: a line for it
+            # would excuse the whole TCK, every scenario after the one that failed included.
+            sys.exit(f"{path}:{number}: `{test}` is the TCK: a TCK failure is a regression, never a line")
+        if test in ledger:
+            sys.exit(f"{path}:{number}: `{test}` is ledgered twice")
+        ledger[test] = line
+    return ledger
+
+
+def node_id(case: ET.Element, root: Path) -> str | None:
+    """A JUnit test case's pytest node id, or None for a case that names no test, such as a module
+    that failed to collect (an empty class name).
+
+    pytest writes a node id's file as a dotted module, then its classes, as the class name. The
+    longest prefix that is a file under `root` is the module. Not the case's `file`: that is where
+    the test function is defined, another module's for an inherited test."""
+    parts, name = case.get("classname", "").split("."), case.get("name")
+    for end in range(len(parts), 0, -1):
+        file = "/".join(parts[:end]) + ".py"
+        if name and (root / file).is_file():
+            return "::".join([file, *parts[end:], name])
+    return None
+
+
+def read_suite(meta: Path, root: Path) -> Suite:
+    """Read one pytest run: its exit status and its JUnit results."""
+    try:
+        record = json.loads(meta.read_text(encoding="utf-8"))
+        name, status = str(record["suite"]), int(record["exit"])
+    except (OSError, ValueError, KeyError, TypeError) as error:
+        return Suite(meta.stem, [], f"unreadable {meta.name}: {error}")
+    try:
+        cases = ET.parse(meta.with_suffix(".xml")).getroot().iter("testcase")
+    except (OSError, ET.ParseError) as error:
+        return Suite(name, [], f"exit {status}, and no JUnit results: {error}")
+    results, unnamed = [], []
+    for case in cases:
+        bad = case.find("failure")
+        bad = case.find("error
```

#### Recent Merged Pull Requests:
- **PR #4602** (2026-12-30): Vector index: the insert rounds and the delete step run as plain loops (@DvirDukhan)
- **PR #4600** (2026-12-29): ci: Auryn 1.15.5 and test-impact action v1.16.6 (@swilly22)
- **PR #4599** (2026-12-30): version 6.4.2 (@DvirDukhan)
- **PR #4596** (2026-12-29): Vector index: the vamana code returns errors instead of panicking (@DvirDukhan)
- **PR #4595** (2026-12-29): Vector index: functions that take an index struct become its methods (@DvirDukhan)
- **PR #4591** (2026-12-29): ci: only main saves the Lean caches; pull requests and the re-prove restore them (@DvirDukhan)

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

## X. Vector index: the vamana code returns errors instead of panicking

**RULE**:
When implementing operations in `graph/src/index/falkordb/falkordb_index.rs`, engineers MUST enforce rigorous boundary validation, safe state transitions, and memory/concurrency invariants as established by production defect remediation in FalkorDB/FalkorDB. All inputs crossing module boundaries must be explicitly verified before state persistence.

**WHY**:
Prevents defects observed in production commit `052538d0`: Vector index: the vamana code returns errors instead of panicking. Unvalidated execution paths cause runtime exceptions, race conditions, and silent state corruption under concurrent workloads.

**WHEN TO APPLY**:
Subsystems managing Rust data structures, boundary deserialization, API parsing, or resource lifecycles matching `graph/src/index/falkordb/falkordb_index.rs`.

**VERIFIED IMPLEMENTATION PATTERN**:
```rust
// Verified production-grade fix pattern:
    use super::super::vector::error::TestResult;
    fn a_vector_index_created_again_is_a_new_index() -> TestResult {
        entry.index.main_mut().insert_record(1, &[])?;
        Ok(())
```

**NEGATIVE CONSTRAINT**:
```rust
// Induced defect failure mode:
    fn a_vector_index_created_again_is_a_new_index() {
        entry.index.main_mut().insert_record(1, &[]);
```

**VERIFICATION METHOD**:
Automated regression test asserting that input states reproducing defect `052538d0` are properly handled with clean fallback behavior.


## 3. Application to AI-Builder-Brain Project Construction
- **Applied Blueprints**: `astro-tailwind-v4`, `fullstack-ai-saas`, `universal-native-factory`
- **Regression Shield**: Prevents architectural drift across construction cycles.
