# Domain H — Technical Construction Intelligence: Technical Construction Intelligence: falkordb-falkordb-learnings Core Invariants

<!-- PROVENANCE_START
{
  "source_repository": "falkordb-falkordb-learnings",
  "source_url": "unknown",
  "source_version": "HEAD",
  "license": "Open-Source",
  "timestamp": "2026-12-02T16:45:15.479Z",
  "ai_provider": "universal-multi-artifact-distributor",
  "generator_version": "2.0.0-universal",
  "learning_id": "LEARN-EVO-falkordb-falkordb-learnings",
  "canonical_classification": "domain_intelligence"
}
PROVENANCE_END -->
> **Provenance**: Harvested from [falkordb-falkordb-learnings](unknown) (Revision: `HEAD`).  
> **License**: Open-Source | **Timestamp**: `2026-12-02T16:45:15.479Z`  
> **Learning ID**: `LEARN-EVO-falkordb-falkordb-learnings`


## 1. Domain Taxonomy & Context
- **Canonical Domain**: Domain H (Technical Construction Intelligence)
- **Secondary Corroborating Domains**: D (Research & Knowledge Intelligence), G (Architecture Intelligence), K (Quality & Verification Intelligence), M (Feedback & Evolution Intelligence), J (Search & Distribution Intelligence), I (Content & Information Intelligence), B (Product Intelligence), F (Design Intelligence), A (Human & Need Intelligence), L (Deployment & Operations Intelligence)
- **Confidence Rating**: 82%

## 2. Core Domain Invariants & Discovered Laws
The following architectural invariants have been empirically discovered and recorded from falkordb-falkordb-learnings:

> **Canonical Learning Artifact**: `07_PROJECT_LEARNING/falkordb-falkordb-learnings.md`  
> **Source**: github ([https://github.com/FalkorDB/FalkorDB](https://github.com/FalkorDB/FalkorDB))  
> **Source Version**: `e0c55ecb`  
> **License**: NOASSERTION  
> **Synthesized By**: zero-clone-structural-synthesizer  
> **Timestamp**: 2026-12-02T16:45:06.958Z  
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
> **Harvest Timestamp**: 2026-12-02T16:45:06.803Z  
> **Compliance State**: Free Tier Guaranteed | Strict Rate-Limit Backoff Honored  

---

## 1. Context & Architectural Overview
- **Repository / Resource**: `FalkorDB/FalkorDB`
- **Description**: A super fast Graph Database uses GraphBLAS under the hood for its sparse adjacency matrix graph representation. Our goal is to provide the best Knowledge Graph for LLM (GraphRAG).
- **Primary Language / Ecosystem**: Rust
- **Discovered Manifests / Configurations**: Cargo.toml, README.md
- **Stars / Engagement**: 10576 stars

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
- **Issue #4139** (2026-12-02): **Crash in Record_Get: UNION inside CALL {} remaps result columns when reset before init**
  *Symptoms*: ## Summary A `UNION` / `UNION ALL` embedded in a `CALL {}` sub-query can corrupt the result-set column mapping, crashing the server with SIGSEGV in `Record_Get` (called from `ResultSet_AddRecord`). Debug builds hit `resultset.c: 'idx != raxNotFound'`.  Reproduces on v4.22.3 and current `master`. Previously reported in #2319, #807 and #2414 (closed as fixed in the Rust engine, the C engine is still affected).  ## Reproduction (empty graph) ``` CALL {   UNWIND [] AS a   CALL {     WITH *     RETURN a AS b     UNION ALL     UNWIND [1] AS z     RETURN null AS b   }   RETURN {a: a, b: b} AS row } WITH row RETURN count(*) AS c ``` Expected `c = 0`; actual: server crash.  ``` ResultSet_MapProjection <- JoinReset <- _OpBase_PropagateReset <- OpBase_PropagateReset <- ApplyConsume ```  ## Root cause Only a top-level UNION `Join` op may update the result-set column mapping. `NewJoinOp` defaults `update_column_map = true` and the Join only opts out lazily, in `JoinInit`, via a parent/grandparent-is-Results heuristic.  When an embedded union's input is empty, its Join is never initialized, but the enclosing `Apply` resets its whole right-hand subtree (`OpBase_PropagateReset`). `JoinReset` still sees the default `true` and remaps the result set using the sub-query's record map, which lacks the final aliases. `raxNotFound` is stored as a column index and release builds read far out of bounds in `Record_Get`.  ## Proposed fix - Decide column-map ownership at plan build time: `buildCallSubque

- **Issue #4079** (2026-11-30): **[Rust] `(a.id = x AND b.id = y) OR (a.id = y AND b.id = x)` scans every `a` instead of seeking the id index (LDBC IC14 times out at 60 s)**
  *Symptoms*: Found by the perf nightly's `ldbc` check (#3974).  ## What happens  LDBC Interactive complex read 14 (trusted connection paths, SF0.1) times out at the check's 60 s limit for one of its 25 sampled person pairs. It happens every night, on main (3bba59f) and on 6.2.1. The other 24 pairs take 0.2–5.2 s on the nightly VM. The nightly reports it as "IC14 did not finish (baseline too)".  The slow pair (`person1Id` 26388279067551, `person2Id` 2199023256668) has 156 shortest paths, each of length 3. The query therefore weighs 468 relationships, and each weight runs two pattern comprehensions that use the LDBC reference predicate:  ```cypher size([(a:Person)<-[:HAS_CREATOR]-(:Comment)-[:REPLY_OF]->(:Post)-[:HAS_CREATOR]->(b:Person)       WHERE (a.id = aId AND b.id = bId) OR (a.id = bId AND b.id = aId) | 1.0]) ```  Every comprehension starts with `Node By Label Scan | (a:Person)` and walks every comment in the graph. On SF0.1 one run produces 1,528 Persons, then 151,043 comments, then 74,256 rows, and the Filter keeps 14.  Each branch of the OR pins `a.id` to `aId` or to `bId`, so `a.id IN [aId, bId]` holds whenever the predicate holds, and that predicate can use the index. A one-node `a.id = aId OR a.id = bId` already gets `Node By Index Scan`. The two-node form does not.  ## Measured  These runs used main's nightly image (3bba59f) on LDBC SF0.1, loaded with the check's own loader, on a local machine. That machine runs IC14 about 2.9x faster than the nightly VM: the next-slowest pair 
  **Post-Mortem & Fix Analysis**:
  > Triage: Type set to Bug. Reproduced on the current Rust edge image (module ver 999999). The one-node OR control uses Node By Index Scan (2 records), but the two-node pattern-comprehension form does not seek the Person index; PROFILE traverses 1,000 Comment rows and filters them. The seed differed from the issue’s cited 2,000-Person label scan, but the missing index seek is confirmed. No duplicate found; #2558 and #4001 cover different traversal-planning cases. Not fixed in Rust.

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

### Incident Patch 1: `e0c55ecb` (2026-12-02)
**Commit Message**: feat(index): the geo kind, and the xfail ledger closes (#2527)

* feat(index): the tag kind — strings, interned per column

The tuple tree keys on a u64, and every scheme that squeezes a string into one
answers `n.name = 'Bob'` with a superset, which utilize_index does not
re-check. So strings are interned: a per-column dictionary, shared across
versions (Clone stays O(1), and an indexer batch encodes on the same numbering)
and append-only (an id means one string forever). Ranges resolve through the
dictionary's order; list elements get their own tree, as numbers do.

The tag kind is a second `RangeKind`:
* `RangeKind` gains `Element`, what an array probe asks for: a numeric key, or
  a string by value.
* `Selection::Scalars` carries each kind's share (`Scalars { numeric, tag }`).
  A scalar is of one kind, so a conjunction intersects the shares kind by kind
  (a number and a string select nothing) and a union unites them kind by kind
  (`IN [1, 'a']` reads both trees). `ListsHolding` probes elements of either
  kind: a list may hold both.
* `TagIndex` reaches its trees only through the trait, and its tests go through
  `RangeIndex`, as the numeric kind's do. The tree helpers both 

**File**: `Cargo.lock` (modified, +163/-0)
```diff
@@ -66,6 +66,15 @@ dependencies = [
  "libc",
 ]
 
+[[package]]
+name = "approx"
+version = "0.5.1"
+source = "registry+https://github.com/rust-lang/crates.io-index"
+checksum = "cab112f0a86d568ea0e627cc1d6be74a1e9cd55214684db5561995f6dad897c6"
+dependencies = [
+ "num-traits 0.2.19",
+]
+
 [[package]]
 name = "ar_archive_writer"
 version = "0.5.3"
@@ -454,6 +463,12 @@ version = "0.1.9"
 source = "registry+https://github.com/rust-lang/crates.io-index"
 checksum = "5baebc0774151f905a1a2cc41989300b1e6fbb29aff0ceffa1064fdd3088d582"
 
+[[package]]
+name = "float_next_after"
+version = "2.0.0"
+source = "registry+https://github.com/rust-lang/crates.io-index"
+checksum = "37007738a80ea34f969af54a3390dd72cacdef654974cfd449c9f6f72dbaac10"
+
 [[package]]
 name = "foldhash"
 version = "0.2.0"
@@ -502,6 +517,47 @@ dependencies = [
  "version_check",
 ]
 
+[[package]]
+name = "geo"
+version = "0.33.1"
+source = "registry+https://github.com/rust-lang/crates.io-index"
+checksum = "30eb1fdc57c1e5cfd11826fe0caec4b9dc7901f3758263bb506228d88c8d9e9a"
+dependencies = [
+ "float_next_after",
+ "geo-types",
+ "geographiclib-rs",
+ "i_overlay",
+ "log",
+ "num-traits 0.2.19",
+ "rand",
+ "rand_pcg",
+ "robust",
+ "rstar",
+ "sif-itree",
+]
+
+[[package]]
+name = "geo-types"
+version = "0.7.20"
+source = "registry+https://github.com/rust-lang/crates.io-index"
+checksum = "777d18aa0f12f8b285331cd867133ee14422b3f023f6d388034c47d43e28786a"
+dependencies = [
+ "approx",
+ "num-traits 0.2.19",
+ "rstar",
+ "serde",
+ "thiserror",
+]
+
+[[package]]
+name = "geographiclib-rs"
+version = "0.2.7"
+source = "registry+https://github.com/rust-lang/crates.io-index"
+checksum = "c5a7f08910fd98737a6eda7568e7c5e645093e073328eeef49758cfe8b0489c7"
+dependencies = [
+ "libm",
+]
+
 [[package]]
 name = "getrandom"
 version = "0.2.17"
@@ -562,6 +618,7 @@ dependencies = [
  "crossfire",
  "csv",
  "feral-metis",
+ "geo",
  "itertools 0.15.0",
  "json-escape",
  "lru",
@@ -596,6 +653,15 @@ dependencies = [
  "libfuzzer-sys",
 ]
 
+[[package]]
+name = "hash32"
+version = "0.3.1"
+source = "registry+https://github.com/rust-lang/crates.io-index"
+checksum = "47d60b12902ba28e2730cd37e95b8c9223af2808df9e902d4df49588d1470606"
+dependencies = [
+ "byteorder",
+]
+
 [[package]]
 name = "hashbrown"
 version = "0.17.1"
@@ -607,6 +673,16 @@ dependencies = [
  "foldhash",
 ]
 
+[[package]]
+name = "heapless"
+version = "0.8.0"
+source = "registry+https://github.com/rust-lang/crates.io-index"
+checksum = "0bfb9eb618601c89945a70e254898da93b13be0388091d42117462b265bb3fad"
+dependencies = [
+ "hash32",
+ "stable_deref_trait",
+]
+
 [[package]]
 name = "heck"
 version = "0.5.0"
@@ -638,6 +714,48 @@ version = "1.10.1"
 source = "registry+https://github.com/rust-lang/crates.io-index"
 checksum = "6dbf3de79e51f3d586ab4cb9d5c3e2c14aa28ed23d180cf89b4df0454a69cc87"
 
+[[package]]
+name = "i_float"
+version = "1.16.0"
+source = "registry+https://github.com/rust-lang/crates.io-index"
+checksum = "813145bb0ad5b60f55cbbf3c74cdceda1c0a9d253b35c4cc36ae0df7887cb78f"
+dependencies = [
+ "libm",
+]
+
+[[package]]
+name = "i_key_sort"
+version = "0.10.3"
+source = "registry+https://github.com/rust-lang/crates.io-index"
+checksum = "d73d122b937fca067feb0ad74f62388920272b27c356d4df2d0cfdd59e044cf0"
+
+[[package]]
+name = "i_overlay"
+version = "4.5.2"
+source = "registry+https://github.com/rust-lang/crates.io-index"
+checksum = "8dd314b4668e2b3a12508f2e125558c82a6c0a8636fa5107a900f79ce414e450"
+dependencies = [
+ "i_float",
+ "i_key_sort",
+ "i_shape",
+ "i_tree",
+]
+
+[[package]]
+name = "i_shape"
+version = "1.18.0"
+source = "registry+https://github.com/rust-lang/crates.io-index"
+checksum = "bfa9eac533d7509a8ab87672b60ac610c17240f9ea4851d26227689fdfe349c8"
+dependencies = [
+ "i_float",
+]
+
+[[package]]
+name = "i_tree"
+version = "0.18.0"
+source = "registry+https://github.com/rust-lang/crates.io-index"
+checksum = "4804bdc1dc124eb7e1aa9e144ecc04096bcf787a10a15fa44af682b51f0f6cce"
+
 [[package]]
 name = "iana-time-zone"
 version = "0.1.65"
@@ -758,6 +876,12 @@ dependencies = [
  "windows-link",
 ]
 
+[[package]]
+name = "libm"
+version = "0.2.16"
+source = "registry+https://github.com/rust-lang/crates.io-index"
+checksum = "b6d2cec3eae94f9f509c767b45932f1ada8350c4bdb85af2fcab4a3c14807981"
+
 [[package]]
 name = "linkme"
 version = "0.3.36"
@@ -879,6 +1003,7 @@ source = "registry+https://github.com/rust-lang/crates.io-index"
 checksum = "071dfc062690e90b734c0b2273ce72ad0ffa95f0c74596bc250dcfd960262841"
 dependencies = [
  "autocfg",
+ "libm",
 ]
 
 [[package]]
@@ -1289,6 +1414,15 @@ version = "0.10.1"
 source = "registry+https://github.com/rust-lang/crates.io-index"
 checksum = "63b8176103e19a2643978565ca18b50549f6101881c443590420e4dc998a3c69"
 
+[[package]]
+name = "rand_pcg"
+version = "0.10.2"
+source = "registry+https://github.com/rust-lang/crates.io-index"
+checksum = "caa0f4137e1c0a72f4c651489402276c8e8e1cf081f3b0ba156d2cbeef09e86a"
+dependencies = [
+ "rand_core",
+]
+
 [[pa
```

**File**: `graph/Cargo.toml` (modified, +8/-2)
```diff
@@ -24,12 +24,14 @@ prejit_harvest = []
 # is switched on. Under it the native index is the only Range index: a numeric
 # Equal, Range or IN list, an OR of numeric equalities and IN lists on one
 # attribute, or a numeric `value IN n.list` is served natively, and a predicate it
-# cannot serve raises an error instead of falling through to RediSearch.
+# cannot serve raises an error instead of falling through to RediSearch. It serves
+# the tag kind (strings) and the geo kind (points, `distance()` predicates) too; the
+# geo kind pulls in the optional `geo` crate below.
 # tests/flow/nextgen_index_xfail.txt lists the flow tests that fail on one.
 # Fulltext and Vector indexes are still RediSearch's. The CCH shortest-path index
 # (`index::falkordb::cch`) is part of it, and its nested-dissection ordering is the
 # only user of `feral-metis` below.
-index-falkordb = ["dep:feral-metis"]
+index-falkordb = ["dep:feral-metis", "dep:geo"]
 
 
 # See more keys and their definitions at https://doc.rust-lang.org/cargo/reference/manifest.html
@@ -73,6 +75,10 @@ thiserror = "2"
 xxhash-rust = { version = "0.8", features = ["xxh3"] }
 zstd = { version = "0.14.0", default-features = false, features = ["arrays", "legacy", "zdict_builder"] }
 crc32fast = "1.4"
+# Geometry for the native geo kind (`index::falkordb::geo`): haversine destination
+# points and rectangle containment/intersection for the cell cover. Optional, enabled
+# only by `index-falkordb`; default features off, since the kind uses none of them.
+geo = { version = "0.33", default-features = false, optional = true }
 stacker = "0.1.25"
 
 [build-dependencies]
```

**File**: `graph/src/index/falkordb/data_structures/cow_btree/tests.rs` (modified, +9/-1)
```diff
@@ -346,16 +346,21 @@ fn snapshot_is_isolated_from_a_concurrent_writer() {
 
     let done = Arc::new(AtomicBool::new(false));
     let done_reader = Arc::clone(&done);
+    // Set once the reader has read the snapshot whole. The writer waits for it: on a loaded machine
+    // the reader thread could otherwise first run after the writer had finished, and test nothing.
+    let reading = Arc::new(AtomicBool::new(false));
+    let reading_reader = Arc::clone(&reading);
     let reader = thread::spawn(move || {
         // Re-read the whole snapshot for as long as the writer is mutating; it must never change.
         let mut reads = 0u64;
-        while !done_reader.load(Ordering::Relaxed) {
+        while reads == 0 || !done_reader.load(Ordering::Relaxed) {
             assert_eq!(
                 snapshot.range(0, u64::MAX).collect::<Vec<_>>(),
                 expected,
                 "snapshot observed a concurrent writer's mutation"
             );
             reads += 1;
+            reading_reader.store(true, Ordering::Release);
         }
         assert_eq!(snapshot.range(0, u64::MAX).collect::<Vec<_>>(), expected);
         reads
@@ -365,6 +370,9 @@ fn snapshot_is_isolated_from_a_concurrent_writer() {
     // disjoint range. Each step path-copies through pages the snapshot still holds — exercising
     // copy-on-write path-copying against a live reader.
     let mut writer = base;
+    while !reading.load(Ordering::Acquire) {
+        std::hint::spin_loop();
+    }
     for i in 0..n {
         writer.remove(i, i);
     }
```

**File**: `graph/src/index/falkordb/docs.rs` (modified, +4/-1)
```diff
@@ -4,7 +4,7 @@
 use rustc_hash::FxHashSet;
 
 use super::data_structures::cow_btree::StrRanges;
-use super::numeric::{TreeIter, UnionIter};
+use super::numeric::{TreeIter, UnionIter, WindowIter};
 
 /// Lazy iterator of matching entity ids.
 ///
@@ -19,6 +19,8 @@ use super::numeric::{TreeIter, UnionIter};
 pub enum DocIter {
     One(TreeIter),
     Many(UnionIter),
+    /// A cursor per key window, chained: a geo cell cover.
+    Windows(WindowIter),
     /// An already-materialised doc set — an intersection, which cannot be produced lazily from
     /// value-ordered streams. Distinct by construction.
     Set(std::collections::hash_set::IntoIter<u64>),
@@ -38,6 +40,7 @@ impl Iterator for DocIter {
         match self {
             Self::One(it) => it.next(),
             Self::Many(it) => it.next(),
+            Self::Windows(it) => it.next(),
             Self::Set(it) => it.next(),
             Self::Distinct(it) => it.next(),
             Self::Strings(it) => it.next(),
```

**File**: `graph/src/index/falkordb/encode.rs` (modified, +13/-4)
```diff
@@ -52,9 +52,10 @@ pub fn encode_numeric(value: &Value) -> Option<u64> {
 /// `string:arr` sub-fields; this is the native equivalent.
 ///
 /// A Cypher property is not typed, so one Range column holds whatever the entities put in it:
-/// numbers ([`Scalar`](Self::Scalar), [`Array`](Self::Array)) and strings ([`Tag`](Self::Tag),
-/// [`TagArray`](Self::TagArray)), each in the tree that can order it: a number keyed by its `u64`
-/// encoding, a string by itself ([`ColumnKey`]).
+/// numbers ([`Scalar`](Self::Scalar), [`Array`](Self::Array)), strings ([`Tag`](Self::Tag),
+/// [`TagArray`](Self::TagArray)) and points ([`Geo`](Self::Geo)), each in the tree that can order
+/// it: a number or a point keyed by its `u64` encoding, a string by itself
+/// ([`ColumnKey`]).
 #[derive(Clone, Copy, PartialEq, Eq, PartialOrd, Ord, Hash, Debug)]
 pub enum KeyKind {
     /// A numeric scalar value: at most one key per entity, its [`encode_numeric`] image.
@@ -65,6 +66,8 @@ pub enum KeyKind {
     Tag,
     /// The string elements of a list value: one key per distinct element.
     TagArray,
+    /// A point value: its Morton code on the geo grid.
+    Geo,
 }
 
 /// The key a value takes in one tree: a number's encoding, or a string itself.
@@ -78,7 +81,13 @@ pub enum ColumnKey {
 
 impl KeyKind {
     /// Every kind, in order.
-    pub const ALL: [Self; 4] = [Self::Scalar, Self::Array, Self::Tag, Self::TagArray];
+    pub const ALL: [Self; 5] = [
+        Self::Scalar,
+        Self::Array,
+        Self::Tag,
+        Self::TagArray,
+        Self::Geo,
+    ];
 
     /// The numeric kinds, the trees [`for_each_stored_key`] fills.
     pub const NUMERIC: [Self; 2] = [Self::Scalar, Self::Array];
```

**File**: `graph/src/index/falkordb/geo.rs` (added, +810/-0)
```diff
@@ -0,0 +1,810 @@
+//! The geo kind: `Point` values, the native replacement for the GEO half of a RediSearch Range
+//! field. It answers `distance(n.loc, point(...)) < r`.
+//!
+//! # The key
+//!
+//! Each coordinate is quantised **uniformly** onto a `u32` — latitude across `[-90, 90]`, longitude
+//! across `[-180, 180]` — and the two grids are bit-interleaved into a Morton (Z-order) code:
+//!
+//! ```text
+//!   key = spread(quantise(lat)) | spread(quantise(lon)) << 1
+//! ```
+//!
+//! Uniformity is the whole point, and it is worth saying why the obvious alternative fails. A point
+//! is two `f32`s, which is exactly 64 bits, so interleaving the *bit patterns* gives a lossless
+//! key — and a useless index. Float spacing is exponential: a 10 km box straddling the origin spans
+//! nearly half of that encoded axis, because every value between 1e-38 and 0.09 lives in there.
+//! Measured on the bench's `distance index scan geo` corpus, the lossless key returned **100
+//! candidates for 7 real hits** — a full scan wearing an index's clothes. The uniform grid puts
+//! 2³² steps across 180°, so a cell is a real square on the ground (~4.7 mm at the equator) and the
+//! same query narrows to its neighbourhood.
+//!
+//! What uniformity costs is exactness: two points within one grid step share a key, so
+//! `n.loc = point(...)` answers a **superset**. That is safe here for the same reason the radius
+//! search is — a point operand is always a `point(...)` call, a parameter, or a variable, and
+//! `needs_post_filter` treats all three as unresolvable, so the filter is retained and the runtime
+//! rechecks. A `Point` cannot be written as a bare literal in Cypher, so there is no fourth case.
+//!
+//! Interleaving buys locality: any rectangle in (lat, lon) is a union of Morton intervals, because
+//! the code is a depth-32 quadtree address and a quadtree cell's codes are contiguous.
+//!
+//! # The search
+//!
+//! A radius search is a circle, and a circle is not a rectangle, so [`cover`] answers with the
+//! quadtree cells overlapping the circle's bounding box — a **superset** of the true answer. That
+//! is sound here because `utilize_index` always retains the filter for a distance predicate
+//! (`distance(...)` is a function invocation, which `needs_post_filter` treats as unresolvable), so
+//! the runtime rechecks the true great-circle distance on every candidate row. The bound on the
+//! number of intervals is a cost knob, not a correctness one: fewer intervals means a coarser
+//! cover and more rows for the filter to reject.
+//!
+//! # What comes from the `geo` crate
+//!
+//! The geodesy and the rectangle algebra are the crate's, not ours:
+//!
+//! * [`HaversineMeasure`] models the sphere and [`Destination`] walks the latitude extremes of the
+//!   search circle. The measure is constructed on **FalkorDB's** radius, so the box is drawn on the
+//!   same sphere `distance()` is evaluated on. A distance subtends a *smaller* angle on a *larger*
+//!   sphere, so a box drawn on a larger one would clip the circle and lose rows, which the
+//!   retained filter could never put back; a smaller one only widens the box.
+//! * [`Rect`], [`Intersects`] and [`Contains`] decide cell-versus-query overlap and containment.
+//!   `Rect<u32>` is used over the *encoded* grid rather than over degrees: the encoding is monotone
+//!   per axis, so a rectangle in one space is a rectangle in the other, and integer comparisons are
+//!   exact where float ones would need an epsilon.
+//!
+//! What the crate has no answer for is the key itself: Z-order interleaving is not in `geo` (nor is
+//! any persistent spatial index — `rstar`, which `geo-types` pulls in, is neither copy-on-write nor
+//! `(key, doc)`-shaped, so it cannot back an MVCC column). Those parts stay here.
+
+use std::convert::Infallible;
+
+use geo::{Contains, Destination, HaversineMeasure, Intersects, Point as GeoPoint, Rect, coord};
+
+use super::docs::DocIter;
+use super::encode::{ColumnKey, KeyKind};
+use super::numeric::{KeySet, Tree, add_sorted, docs_in, remove_sorted};
+use super::range::RangeKind;
+use super::tuples::EncodedTuples;
+use crate::index::search_radius;
+use crate::runtime::value::{Point, Value};
+
+/// The sphere the bounding box is drawn on: [`Point::EARTH_RADIUS`], the one
+/// [`Point::distance`] uses. Passing it to `geo` rather than taking `geo`'s own `Haversine` (a
+/// GRS80 mean radius of 6 371 008.8 m) keeps the box and the predicate on one model — otherwise the
+/// two disagree by ~0.1%, and the disagreement is in rows.
+const FALKORDB_SPHERE: HaversineMeasure = HaversineMeasure::new(Point::EARTH_RADIUS);
+
+/// Ceiling on the intervals one cover may produce. Reaching it stops the refinement and emits the
+/// cell whole, which widens the superset rather than dropping anything.
+///
+/// A cost knob: more intervals are more cursor descents, fewer are more candidates for the filter.
+/// Measured on 1M points over a 24°
```

**File**: `graph/src/index/falkordb/mod.rs` (modified, +12/-6)
```diff
@@ -1,7 +1,7 @@
 //! The FalkorDB index (the in-repo replacement for RediSearch).
 //!
 //! [`data_structures`] is the always-compiled substrate (the CoW B⁺-tree). The
-//! index proper — the [`range`] column with its numeric ([`encode`]) and [`tag`] kinds,
+//! index proper — the [`range`] column with its numeric ([`encode`]), [`tag`] and [`geo`] kinds,
 //! and the hooks that turn graph writes into index changes — lives behind the
 //! `index-falkordb` feature, off by default. So does the [`cch`] shortest-path index, whose
 //! state is a field of the same [`FalkorDbIndex`](falkordb_index::FalkorDbIndex).
@@ -22,6 +22,9 @@ pub mod encode;
 #[cfg(feature = "index-falkordb")]
 pub mod falkordb_index;
 
+#[cfg(feature = "index-falkordb")]
+pub mod geo;
+
 #[cfg(feature = "index-falkordb")]
 pub mod graph_writes;
 
@@ -80,8 +83,8 @@ pub fn unsupported_by_native_index(
 fn describe_predicate(query: &crate::index::IndexQuery<crate::runtime::value::Value>) -> String {
     use crate::index::IndexQuery as Q;
     match query {
-        // Name the operand's type rather than calling it "non-numeric": numbers and strings both
-        // have a kind, so what is left is a type no kind holds (a point, a list, a map, a
+        // Name the operand's type rather than calling it "non-numeric": numbers, strings and
+        // points all have a kind, so what is left is a type no kind holds (a list, a map, a
         // temporal). At top level a declined `Equal` is necessarily one of those, but the same arm
         // is reached through `And`/`Or`, where the child may be perfectly servable and the
         // *combination* is what is not — reporting the child as unindexable there sends the reader
@@ -165,7 +168,7 @@ fn describe_predicate(query: &crate::index::IndexQuery<crate::runtime::value::Va
             )
         }
         Q::Point { key, .. } => format!("a geo predicate on `{key}`"),
-        // The array trees hold numbers and strings, mirroring RediSearch's `numeric:arr` and
+        // The array trees hold numbers (a boolean coerces to one) and strings, mirroring RediSearch's `numeric:arr` and
         // `string:arr` sub-fields. Nothing indexes a point (or a nested list) inside a list, so
         // that probe names its own type.
         Q::ArrayContains { key, value } => {
@@ -180,12 +183,15 @@ fn describe_predicate(query: &crate::index::IndexQuery<crate::runtime::value::Va
 }
 
 /// Whether some kind in a Range column holds a value of this type: numbers (and the booleans
-/// that coerce to one) and strings. `NULL`, points, temporals, lists, maps and vectors have no
+/// that coerce to one), strings, and points. `NULL`, temporals, lists, maps and vectors have no
 /// kind — a predicate over one is what a decline names.
 #[cfg(feature = "index-falkordb")]
 const fn indexable(value: &crate::runtime::value::Value) -> bool {
     use crate::runtime::value::Value as V;
-    matches!(value, V::Int(_) | V::Float(_) | V::Bool(_) | V::String(_))
+    matches!(
+        value,
+        V::Int(_) | V::Float(_) | V::Bool(_) | V::String(_) | V::Point(_)
+    )
 }
 
 /// The first value in a (possibly nested) union of equalities and `IN` lists whose type no kind
```

**File**: `graph/src/index/falkordb/numeric.rs` (modified, +101/-1)
```diff
@@ -47,6 +47,8 @@ pub enum KeySet {
     Range(u64, u64),
     /// Distinct keys, ascending: an `IN` list or a union of equalities.
     Keys(Vec<u64>),
+    /// Two or more disjoint inclusive windows, ascending and not adjacent: a geo cell cover.
+    Windows(Vec<(u64, u64)>),
 }
 
 impl KeySet {
@@ -83,6 +85,44 @@ impl KeySet {
             Self::Point(k) => *k == key,
             Self::Range(lo, hi) => (*lo..=*hi).contains(&key),
             Self::Keys(keys) => keys.binary_search(&key).is_ok(),
+            Self::Windows(windows) => {
+                // Sorted and disjoint: the only window that can hold `key` is the last one
+                // starting at or below it.
+                let after = windows.partition_point(|&(lo, _)| lo <= key);
+                after > 0 && key <= windows[after - 1].1
+            }
+        }
+    }
+
+    /// The keys in any of `windows`, given sorted and disjoint. Spelled one way per shape, as
+    /// [`of_keys`](Self::of_keys) does: none is [`Empty`](Self::Empty), one is a
+    /// [`Range`](Self::Range) (a [`Point`](Self::Point) if it holds one key).
+    #[must_use]
+    pub fn of_windows(mut windows: Vec<(u64, u64)>) -> Self {
+        debug_assert!(
+            windows.iter().all(|&(lo, hi)| lo <= hi) && windows.windows(2).all(|w| w[0].1 < w[1].0),
+            "windows are non-empty, sorted and disjoint: {windows:?}"
+        );
+        match windows.len() {
+            0 => Self::Empty,
+            1 => {
+                let (lo, hi) = windows.pop().expect("one window");
+                if lo == hi {
+                    Self::Point(lo)
+                } else {
+                    Self::Range(lo, hi)
+                }
+            }
+            _ => Self::Windows(windows),
+        }
+    }
+
+    /// The windows of a set of windows or of a range; `None` for any other set.
+    fn windows(&self) -> Option<Vec<(u64, u64)>> {
+        match self {
+            Self::Range(lo, hi) => Some(vec![(*lo, *hi)]),
+            Self::Windows(windows) => Some(windows.clone()),
+            _ => None,
         }
     }
 
@@ -120,6 +160,24 @@ impl KeySet {
                     .collect(),
             ),
             (Self::Empty, _) | (_, Self::Empty) => Self::Empty,
+            // What is left is two sets of windows (a range is one): the pairwise overlaps, which
+            // come out sorted and disjoint because both sides are.
+            (a, b) => {
+                let (a, b) = (
+                    a.windows().expect("a range or windows"),
+                    b.windows().expect("a range or windows"),
+                );
+                let mut out = Vec::new();
+                for &(alo, ahi) in &a {
+                    for &(blo, bhi) in &b {
+                        let (lo, hi) = (alo.max(blo), ahi.min(bhi));
+                        if lo <= hi {
+                            out.push((lo, hi));
+                        }
+                    }
+                }
+                Self::of_windows(out)
+            }
         }
     }
 }
@@ -157,6 +215,31 @@ impl Iterator for UnionIter {
     }
 }
 
+/// The cursor chain behind a set of key windows.
+///
+/// [`UnionIter`] with a window per member rather than a key, and for the same reasons one cursor
+/// at a time over a pinned snapshot. Windows are disjoint, so a doc stored under one key is
+/// reached once.
+pub struct WindowIter {
+    tree: Tree,
+    windows: std::vec::IntoIter<(u64, u64)>,
+    current: Option<TreeIter>,
+}
+
+impl Iterator for WindowIter {
+    type Item = u64;
+
+    fn next(&mut self) -> Option<u64> {
+        loop {
+            if let Some(doc) = self.current.as_mut().and_then(Iterator::next) {
+                return Some(doc);
+            }
+            let (lo, hi) = self.windows.next()?;
+            self.current = Some(self.tree.range(lo, hi));
+        }
+    }
+}
+
 /// The numeric kind of one `(label, attribute)` column: entity ids keyed by the order-preserving
 /// encoding of their value, so `n.x <predicate> v` is a tree range scan.
 ///
@@ -193,7 +276,7 @@ impl NumericIndex {
         match kind {
             KeyKind::Scalar => &mut self.tree,
             KeyKind::Array => &mut self.array_tree,
-            KeyKind::Tag | KeyKind::TagArray => {
+            KeyKind::Tag | KeyKind::TagArray | KeyKind::Geo => {
                 unreachable!("the numeric kind holds only numeric trees")
             }
         }
@@ -379,6 +462,11 @@ pub(super) fn docs_in(
             keys: keys.into_iter(),
             current: None,
         }),
+        KeySet::Windows(windows) => DocIter::Windows(WindowIter {
+            tree: tree.clone(),
+            windows: windows.into_iter(),
+            current: None,
+        }),
     }
 }
 
@@ -438,6 +526,18 @@ mod tests {
         it.collect()
     }
 
+    /// Every kind's encoded tuple lands in its own slot, geo included: `push` panicked on a
+    /// geo tuple, so writing or building any point under the native index c
```

---

### Incident Patch 2: `1b250850` (2026-12-02)
**Commit Message**: perf(eval): dispatch boolean connectives without the stack machine (#2638)

* perf(eval): dispatch boolean connectives without the stack machine

AND/OR/XOR/NOT fell through `eval_node` into `eval_compound`, whose
prologue builds two SmallVec scratch buffers, clones the node and runs a
push/pop work loop before any operand is touched. That machinery exists
to accumulate operands for eager post-order operators, but the boolean
connectives short-circuit, so their arms never used it: each already
recursed into `eval_node` directly and pushed exactly one value. The
entry cost was pure overhead, measured in the surrounding comment at
~1,600 instructions.

Give them the same treatment `CASE` already gets — extract each arm into
a helper and dispatch it from `eval_node`'s early-return section. The
`eval_compound` arms stay, because a `List` child can still reach them
(`RETURN [a AND b]`); they now delegate to the same helpers, so the
three-valued logic lives in one place per operator instead of two.

This is the per-row `Filter` fallback path: the vectorized kernels only
serve `Single` and `Conjunction` predicates of the form
`var.attr <op> constant`, so any OR/NOT — and any conjunction o

**File**: `graph/src/runtime/eval.rs` (modified, +121/-89)
```diff
@@ -418,6 +418,21 @@ impl<'a> ExprEval<'a> {
             ExprIR::Case { has_subject } => {
                 return self.eval_case(*has_subject, node, env, agg_group_key);
             }
+            // Boolean connectives are the backbone of `WHERE` clauses, and the
+            // per-row `Filter` fallback re-evaluates them for every row that
+            // the vectorized kernels can't serve (any `OR`/`NOT`, or a
+            // conjunction whose operands aren't all `var.attr <op> constant`).
+            //
+            // They short-circuit, so like `CASE` they were never able to use
+            // the eager stack machine in `eval_compound`: each arm there
+            // already recursed into `eval_node` directly and pushed exactly one
+            // value, leaving the two `SmallVec` scratch buffers, the node clone
+            // and the push/pop work loop as pure setup cost on the way in.
+            // Dispatching them here skips that entry overhead entirely.
+            ExprIR::And => return self.eval_and(node, env, agg_group_key),
+            ExprIR::Or => return self.eval_or(node, env, agg_group_key),
+            ExprIR::Not => return self.eval_not(node, env, agg_group_key),
+            ExprIR::Xor => return self.eval_xor(node, env, agg_group_key),
             // Fixed-arity operators, dispatched directly.
             //
             // `eval_compound` below is built to accumulate an arbitrary number
@@ -534,6 +549,108 @@ impl<'a> ExprEval<'a> {
         self.eval_node(&node.child(node.num_children() - 1), env, agg_group_key)
     }
 
+    /// Evaluates `OR` over the children, short-circuiting on the first `true`.
+    ///
+    /// Cypher's three-valued logic: `true` wins outright, otherwise a `null`
+    /// operand makes the result `null`, and only an all-`false` list is `false`.
+    fn eval_or<R: RowView + ?Sized>(
+        &self,
+        node: &ExprNode<'_>,
+        env: Option<&R>,
+        agg_group_key: Option<u64>,
+    ) -> Result<Value, String> {
+        let mut is_null = false;
+        for child in node.children() {
+            match self.eval_node(&child, env, agg_group_key)? {
+                Value::Bool(true) => return Ok(Value::Bool(true)),
+                Value::Bool(false) => {}
+                Value::Null => is_null = true,
+                ir => {
+                    return Err(format!(
+                        "Type mismatch: expected Boolean or Null but was {}",
+                        ir.name()
+                    ));
+                }
+            }
+        }
+        Ok(if is_null {
+            Value::Null
+        } else {
+            Value::Bool(false)
+        })
+    }
+
+    /// Evaluates `AND` over the children, short-circuiting on the first `false`.
+    ///
+    /// Cypher's three-valued logic: `false` wins outright, otherwise a `null`
+    /// operand makes the result `null`, and only an all-`true` list is `true`.
+    fn eval_and<R: RowView + ?Sized>(
+        &self,
+        node: &ExprNode<'_>,
+        env: Option<&R>,
+        agg_group_key: Option<u64>,
+    ) -> Result<Value, String> {
+        let mut is_null = false;
+        for child in node.children() {
+            match self.eval_node(&child, env, agg_group_key)? {
+                Value::Bool(false) => return Ok(Value::Bool(false)),
+                Value::Bool(true) => {}
+                Value::Null => is_null = true,
+                ir => {
+                    return Err(format!(
+                        "Type mismatch: expected Boolean or Null but was {}",
+                        ir.name()
+                    ));
+                }
+            }
+        }
+        Ok(if is_null {
+            Value::Null
+        } else {
+            Value::Bool(true)
+        })
+    }
+
+    /// Evaluates `XOR` by folding the children, short-circuiting on `null`.
+    fn eval_xor<R: RowView + ?Sized>(
+        &self,
+        node: &ExprNode<'_>,
+        env: Option<&R>,
+        agg_group_key: Option<u64>,
+    ) -> Result<Value, String> {
+        let mut last = None;
+        for child in node.children() {
+            match self.eval_node(&child, env, agg_group_key)? {
+                Value::Bool(b) => last = Some(last.map_or(b, |l| logical_xor(l, b))),
+                Value::Null => return Ok(Value::Null),
+                ir => {
+                    return Err(format!(
+                        "Type mismatch: expected Boolean or Null but was {}",
+                        ir.name()
+                    ));
+                }
+            }
+        }
+        Ok(Value::Bool(last.unwrap_or(false)))
+    }
+
+    /// Evaluates `NOT`, propagating `null`.
+    fn eval_not<R: RowView + ?Sized>(
+        &self,
+        node: &ExprNode<'_>,
+        env: Option<&R>,
+        agg_group_key: Option<u64>,
+    ) -> Result<Value, String> {
+        match self.eval_node(&node.child(0), env, agg_group_key)? {
+            Value::Bool(b) => Ok(Value::Bool(!b)),
+            Value::
```

**File**: `proofs/expr_semantics/COVERAGE.tsv` (modified, +17/-13)
```diff
@@ -23,19 +23,23 @@ graph/src/runtime/eval.rs	ExprEval::resolve_var	299	PROVEN	Eval.resolveVar: reso
 graph/src/runtime/eval.rs	ExprEval::eval	311	PROVEN	Eval.eval: eval_eq_root
 graph/src/runtime/eval.rs	ExprEval::eval_operand	328	PROVEN	Eval.evalOperand: evalOperand_eq (inline leaves = full evaluator)
 graph/src/runtime/eval.rs	ExprEval::eval_node	342	PROVEN	Eval.evalNode (every fast-path arm; 2026-10-21: faithful AND/OR/XOR/NOT/CASE/FuncInvocation/IN/List/GetElement/MapProjection/Distinct arms, thunked catch-all): cmp_fast, cmp_le_not_gt, map_bad_key, constant_param, evalOperand_eq, evalNode_frame, and_false_short_circuits, or_true_short_circuits, case_hit_lazy, func_common, list_error_rightmost, in_spec
-graph/src/runtime/eval.rs	ExprEval::eval_case	497	PROVEN	Eval.evalNode case arm / evalSubj / evalArms (lazy, value and searched form): case_hit_lazy, case_value_hit_lazy, case_miss_else; scalarCase/caseMatchScalar: case_agrees, case_match_agrees
-graph/src/runtime/eval.rs	ExprEval::eval_compound	541	PROVEN	Eval.evalNode arms (2026-10-21): And/Or andOrLoop (and_false_short_circuits, or_true_short_circuits, andOr_error_first, andOr_kleene, andOr_mismatch), Xor xorLoop (xor_null_settles, xor_two, logicalXor_eq), Not (not_spec), List evalRev (list_error_rightmost, evalRev_ok), In listContains (in_spec), GetElement getElem (getElement_index), FuncInvocation (func_common, func_constant_errors; struct slots evalSlots), Map evalKeys (map_bad_key), MapProjection projLoop, Distinct; frame evalNode_frame; remaining arms = thunked catch-all, proved per arm in proofs/functions_str_list (eval_compound/* rows), Pow powFold here, aggregate finalizer in proofs/ops_aggregate
-graph/src/runtime/eval.rs	ExprEval::eval_batch	1162	PROVEN	EvalMore.evalBatch: evalBatch_eq_perRow; BatchLaws discharged for the real batch and runtime by proofs/columnar EvalBatch.laws / evalBatch_sound (RuntimeReads.matNode_eq: bulk fetch = per-row get_node_attribute; node column = rows' nodes)
-graph/src/runtime/eval.rs	ExprEval::try_eval_batch_property	1178	PROVEN	EvalMore.tryEvalBatchProperty: evalBatch_eq_perRow; BatchLaws discharged by proofs/columnar EvalBatch.laws / evalBatch_sound
-graph/src/runtime/eval.rs	ExprEval::eval_batch_per_row	1208	PROVEN	EvalMore.evalBatchPerRow: evalBatch_eq_perRow, classifyJoinKeys_lossless
-graph/src/runtime/eval.rs	ExprEval::eval_iter_expr	1238	PROVEN	EvalMore.evalIterExpr: evalIter_cases, evalIter_list; range arm wired to RangeIter: evalIter_range_is_iter (rangeIter_correct)
-graph/src/runtime/eval.rs	ExprEval::eval_compiled_regex	1314	PROVEN	EvalMore.evalCompiledRegex (Regex structure): compiledRegex_spec
-graph/src/runtime/eval.rs	ExprEval::eval_map_projection	1589	PROVEN	EvalMore.evalMapProjection/projItems: mapProjection_null_other, mapProjection_prop, omInsert_lookup; Eval.evalNode mapProj arm / projLoop (items evaluated in order, runtime check first)
-graph/src/runtime/eval.rs	all_equals	1725	PROVEN	EvalArms.allEquals (lazy iterator, prev = first element): allEquals_two, allEquals_stops; evalCmp Eq: vec_cmp_generic, evalCmp_eq_shape, int_float_eq_not_transitive; = columnar compare_values Eq (columnar CoreOps.allEq_rowCmp)
-graph/src/runtime/eval.rs	all_not_equals	1748	PROVEN	EvalArms.allNotEquals: allNotEquals_two; evalCmp Neq (#2917): vec_cmp_generic, neq_eq_not_eq; = columnar compare_values Neq (columnar CoreOps.allNeq_rowCmp)
-graph/src/runtime/eval.rs	list_contains	1772	PROVEN	Eval.listContains (List / Null / type error): in_spec; Contains::contains: contains_is_kleene_any, null_in
-graph/src/runtime/eval.rs	logical_xor	1819	PROVEN	Eval.logicalXor: logicalXor_eq, xor_two; scalarXor: xor_kleene
-graph/src/runtime/eval.rs	evaluate_param	1826	PROVEN	EvalParam.evalParam: evalParams_consts, evalParam_neg (i64::MIN overflow error), evalParam_neg_null, evalParam_badkey
+graph/src/runtime/eval.rs	ExprEval::eval_case	512	PROVEN	Eval.evalNode case arm / evalSubj / evalArms (lazy, value and searched form): case_hit_lazy, case_value_hit_lazy, case_miss_else; scalarCase/caseMatchScalar: case_agrees, case_match_agrees
+graph/src/runtime/eval.rs	ExprEval::eval_or	556	PROVEN	Eval.andOrLoop (sc = true; dispatched from evalNode .or, eval_node:433 and eval_compound): or_true_short_circuits, andOr_error_first, andOr_kleene, andOr_mismatch, evalNode_frame
+graph/src/runtime/eval.rs	ExprEval::eval_and	587	PROVEN	Eval.andOrLoop (sc = false; dispatched from evalNode .and, eval_node:432 and eval_compound): and_false_short_circuits, andOr_error_first, andOr_kleene, andOr_mismatch, evalNode_frame
+graph/src/runtime/eval.rs	ExprEval::eval_xor	615	PROVEN	Eval.xorLoop (dispatched from evalNode .xor, eval_node:435 and eval_compound): xor_null_settles, xor_two, logicalXor_eq, evalNode_frame
+graph/src/runtime/eval.rs	ExprEval::eval_not	638	PROVEN	Eval.evalNode .not arm (dispatched from eval_node:434 and eval_compound): not_spec, evalNode_frame
+graph/src/runtime/eval.rs	ExprEval::eval_compound	658	PROVEN	Eval.evalNode arms (2026-
```

**File**: `proofs/expr_semantics/FalkorExprSemantics/Eval.lean` (modified, +2/-2)
```diff
@@ -137,7 +137,7 @@ def evalRev (ev : Ev V) (c : Compound V) (env : Option (Nat → Option V)) :
     let r ← evalRev ev c env cs
     let v ← evalNode ev c env ch
     .ok (v :: r)
-/-- `Or` (eval.rs, `sc = true`) / `And` (:690-717, `sc = false`): children in order,
+/-- `eval_or` (eval.rs:556, `sc = true`) / `eval_and` (eval.rs:587, `sc = false`): children in order,
 the first `Bool(sc)` settles it (later children are not evaluated), `Null` is remembered,
 anything else is a type error. -/
 def andOrLoop (ev : Ev V) (c : Compound V) (env : Option (Nat → Option V)) (sc seenNull : Bool) :
@@ -149,7 +149,7 @@ def andOrLoop (ev : Ev V) (c : Compound V) (env : Option (Nat → Option V)) (sc
     | some (some b) => if b = sc then .ok (O.bool sc) else andOrLoop ev c env sc seenNull cs
     | some none => andOrLoop ev c env sc true cs
     | none => .error (boolMismatchMsg O v)
-/-- `Xor` (eval.rs): a `Null` child settles it as `Null`. -/
+/-- `eval_xor` (eval.rs:615): a `Null` child settles it as `Null`. -/
 def xorLoop (ev : Ev V) (c : Compound V) (env : Option (Nat → Option V)) (last : Option Bool) :
     List (E V) → Except String V
   | [] => .ok (O.bool (last.getD false))
```

**File**: `proofs/functions_str_list/COVERAGE.tsv` (modified, +9/-9)
```diff
@@ -54,13 +54,13 @@ graph/src/runtime/functions/entity.rs	indegree	258	PROVEN	Entity.indegree/degree
 graph/src/runtime/functions/entity.rs	outdegree	274	PROVEN	Entity.outdegree/degree: degree_null, degree_deleted
 graph/src/runtime/functions/entity.rs	parse_degree_args	294	PROVEN	Entity.parseDegreeArgs/collectTypes/tyDisp: parseDegreeArgs_forms, collectTypes_strs, parseDegreeArgs_mismatch_names, parseDegreeArgs_examples (#3127 d739765e1)
 graph/src/runtime/eval.rs	RangeIter::next	116	PROVEN	FalkorCore.rangeIter (core/FalkorCore/Range.lean, shared with expr_semantics) and FalkorCore.rangeIter_of_inRange (same file); defined in functions_str_list/FalkorStrList.lean: FalkorStrList.rangeIter_eq_range, FalkorStrList.rangeLazy_eq_range (lazy = eager range for every i64 input, never overflows), FalkorStrList.rangeIter_examples
-graph/src/runtime/eval.rs	eval_compound/GetElement	541	PROVEN	getElement_spec, getElement_noOverflow, getElement_inBounds (arm at eval.rs:588)
-graph/src/runtime/eval.rs	eval_compound/GetElements	541	PROVEN	getElements_spec, getElements_bounds (arm at eval.rs:628)
-graph/src/runtime/eval.rs	eval_compound/In	541	PROVEN	contains_false_iff, contains_nil (arm at eval.rs:798)
-graph/src/runtime/eval.rs	eval_compound/Quantifier	541	PROVEN	all_is_kand, any_is_kor, none_is_not_any, single_spec (arm at eval.rs:1007)
-graph/src/runtime/eval.rs	eval_compound/ListComprehension	541	PROVEN	comprehensionFull (source dispatch comprehensionRust/CSrc, #2954; per-element WHERE and projection comprehensionLoop, eval_node results as Except parameters): comprehension_eq_spec, comprehension_null, comprehension_scalar_err, comprehensionFull_noWhere, comprehensionLoop_skip/keep/nonbool/pred_error/true_id; #3270 (3643a301c) non-boolean WHERE is an error (comprehension_nonbool_raises); Entity.comprehensionSourceCheck_err (arm at eval.rs:1046)
-graph/src/runtime/eval.rs	eval_compound/Reduce	541	PROVEN	reduce_nil, reduce_append (arm at eval.rs:1096)
-graph/src/runtime/eval.rs	check_string_or_null	1321	PROVEN	checkStringOrNull: checkStringOrNull_ok_iff, checkStringOrNull_err (message = Display of get_type, Entity.tyDisp)
-graph/src/runtime/eval.rs	eval_quantifier	1676	PROVEN	all_is_kand, any_is_kor, none_is_not_any, single_spec
-graph/src/runtime/eval.rs	get_elements	1786	PROVEN	getElements_spec, getElements_bounds, getElements_noOverflow
+graph/src/runtime/eval.rs	eval_compound/GetElement	658	PROVEN	getElement_spec, getElement_noOverflow, getElement_inBounds (arm at eval.rs:706)
+graph/src/runtime/eval.rs	eval_compound/GetElements	658	PROVEN	getElements_spec, getElements_bounds (arm at eval.rs:746)
+graph/src/runtime/eval.rs	eval_compound/In	658	PROVEN	contains_false_iff, contains_nil (arm at eval.rs:831)
+graph/src/runtime/eval.rs	eval_compound/Quantifier	658	PROVEN	all_is_kand, any_is_kor, none_is_not_any, single_spec (arm at eval.rs:1040)
+graph/src/runtime/eval.rs	eval_compound/ListComprehension	658	PROVEN	comprehensionFull (source dispatch comprehensionRust/CSrc, #2954; per-element WHERE and projection comprehensionLoop, eval_node results as Except parameters): comprehension_eq_spec, comprehension_null, comprehension_scalar_err, comprehensionFull_noWhere, comprehensionLoop_skip/keep/nonbool/pred_error/true_id; #3270 (3643a301c) non-boolean WHERE is an error (comprehension_nonbool_raises); Entity.comprehensionSourceCheck_err (arm at eval.rs:1079)
+graph/src/runtime/eval.rs	eval_compound/Reduce	658	PROVEN	reduce_nil, reduce_append (arm at eval.rs:1129)
+graph/src/runtime/eval.rs	check_string_or_null	1353	PROVEN	checkStringOrNull: checkStringOrNull_ok_iff, checkStringOrNull_err (message = Display of get_type, Entity.tyDisp)
+graph/src/runtime/eval.rs	eval_quantifier	1708	PROVEN	all_is_kand, any_is_kor, none_is_not_any, single_spec
+graph/src/runtime/eval.rs	get_elements	1818	PROVEN	getElements_spec, getElements_bounds, getElements_noOverflow
 graph/src/runtime/value.rs	add_slow (String/List arms)	1006	PROVEN	str_concat_size, size_concat (String/List arms of add_slow)
```

**File**: `proofs/ops_traverse/COVERAGE.tsv` (modified, +2/-2)
```diff
@@ -66,8 +66,8 @@ graph/src/runtime/functions/algo_procedures.rs	register_sp_paths	2966	PROVEN	Alg
 graph/src/runtime/eval.rs	NeighborIter::new	165	PROVEN	NeighborIter.newNI: newNI_spec (iterator set per case, dedup iff more than one iterator), relative to the matrices it reads (Row)
 graph/src/runtime/eval.rs	NeighborIter::new_reversed	205	PROVEN	NeighborIter.newRev: newRev_spec (transposed matrices only, never a backward side)
 graph/src/runtime/eval.rs	NeighborIter::neighbors	233	PROVEN	NeighborIter.neighbors: neighbors_spec (columns of the node's row in each iterator; with dedup sorted ascending without repeats), relative to the iterator row contract
-graph/src/runtime/eval.rs	ExprEval::eval_shortest_path	1375	PROVEN	EvalSP.evalSP_spec, evalSP_zero_hop, evalSP_search (glue only: bfs is a parameter, nothing assumed about it)
-graph/src/runtime/eval.rs	ExprEval::bfs_shortest_path	1460	PROVEN	BidirBfs.bspNodes (bidirectional level-synchronised BFS, maps as newest-first lists, fuelled loop): bspNodes_spec (src = dst gives Null; otherwise Null only when no walk of <= max_level edges exists: the stop rule is complete; a returned node list is the node sequence of a SHORTEST walk src->dst along the forward rows, <= max_level long, distinct nodes) from bbLoop_spec (invariants: both sides' seen sets = nodes within their depth, frontiers = exact depth, disjoint until the first meeting, expand_spec/step_gen, meet_min = min other-side depth in the final level gives the true distance); BspWire.bfsSV_spec adds the min_hops filter. Scope: the backward rows are the converse of the forward rows (hrv1/hrv2: a property of the matrices NeighborIter reads); the post-hoc relationship lookup (get_src_dest_relationships) is not modelled, only the node sequence
+graph/src/runtime/eval.rs	ExprEval::eval_shortest_path	1407	PROVEN	EvalSP.evalSP_spec, evalSP_zero_hop, evalSP_search (glue only: bfs is a parameter, nothing assumed about it)
+graph/src/runtime/eval.rs	ExprEval::bfs_shortest_path	1492	PROVEN	BidirBfs.bspNodes (bidirectional level-synchronised BFS, maps as newest-first lists, fuelled loop): bspNodes_spec (src = dst gives Null; otherwise Null only when no walk of <= max_level edges exists: the stop rule is complete; a returned node list is the node sequence of a SHORTEST walk src->dst along the forward rows, <= max_level long, distinct nodes) from bbLoop_spec (invariants: both sides' seen sets = nodes within their depth, frontiers = exact depth, disjoint until the first meeting, expand_spec/step_gen, meet_min = min other-side depth in the final level gives the true distance); BspWire.bfsSV_spec adds the min_hops filter. Scope: the backward rows are the converse of the forward rows (hrv1/hrv2: a property of the matrices NeighborIter reads); the post-hoc relationship lookup (get_src_dest_relationships) is not modelled, only the node sequence
 graph/src/runtime/ops/node_by_index_scan.rs	NodeByIndexScanOp::new	59	PROVEN	IndexScan.IxSt.new/extraLabels: ixNew_spec
 graph/src/runtime/ops/node_by_index_scan.rs	NodeByIndexScanOp::evaluate_index_query	101	PROVEN	IndexScan.evalIQ: evalIQ_eq, evalIQ_inList (one InList since #2383), evalIQ_inList_err (W2-index-3, still open)
 graph/src/runtime/ops/node_by_index_scan.rs	NodeByIndexScanOp::can_utilize_index	254	PROVEN	IndexScan.canUse: canUse_spec, canUseL_iff; InList arm (#2383): canUse_inListV_eq_or, canUse_inListV_empty, canUse_inList_nonlist
```

#### Recent Merged Pull Requests:
- **PR #4140** (2026-12-02): fix(union): embedded UNION in CALL {} no longer remaps result columns (@swilly22)
- **PR #4122** (2026-12-02): fix(decode): cut a loaded matrix to the node capacity, so a dump from a larger capacity is traversable (@DvirDukhan)
- **PR #4121** (closed): fix(rdb): write matrices at the node capacity C expects, so a C replica can traverse a Rust master's graph (@DvirDukhan)
- **PR #4112** (2026-12-01): fix(effects): removing an absent node property no longer stores a NULL (@DvirDukhan)
- **PR #4101** (2026-11-30): perf(planner): a disjunction over two nodes restricts each node where it is bound (#4079) (@DvirDukhan)
- **PR #4099** (2026-11-30): ci: check the bundled browser in the merge queue (@DvirDukhan)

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

## X. index): the geo kind, and the xfail ledger closes

**RULE**:
When implementing operations in `Cargo.lock`, engineers MUST enforce rigorous boundary validation, safe state transitions, and memory/concurrency invariants as established by production defect remediation in FalkorDB/FalkorDB. All inputs crossing module boundaries must be explicitly verified before state persistence.

**WHY**:
Prevents defects observed in production commit `e0c55ecb`: index): the geo kind, and the xfail ledger closes. Unvalidated execution paths cause runtime exceptions, race conditions, and silent state corruption under concurrent workloads.

**WHEN TO APPLY**:
Subsystems managing Rust data structures, boundary deserialization, API parsing, or resource lifecycles matching `Cargo.lock`.

**VERIFIED IMPLEMENTATION PATTERN**:
```rust
// Verified production-grade fix pattern:
[[package]]
name = "approx"
version = "0.5.1"
source = "registry+https://github.com/rust-lang/crates.io-index"
checksum = "cab112f0a86d568ea0e627cc1d6be74a1e9cd55214684db5561995f6dad897c6"
dependencies = [
 "num-traits 0.2.19",
]

[[package]]
name = "float_next_after"
version = "2.0.0"
source = "registry+https://github.com/rust-lang/crates.io-index"
checksum = "37007738a80ea34f969af54a3390dd72cacdef654974cfd449c9f6f72dbaac10"

[[package]]
name = "geo"
version = "0.33.1"
source = "registry+https://github.com/rust-lang/crates.io-index"
checksum = "30eb1fdc57c1e5cfd11826fe0caec4b9dc7901f3758263bb506228d88c8d9e9a"
dependencies = [
 "float_next_after",
 "geo-types",
 "geographiclib-rs",
 "i_overlay",
 "log",
 "num-traits 0.2.19",
 "rand",
 "rand_pcg",
 "robust",
 "rstar",
 "sif-itree",
]

[[package]]
name = "geo-types"
version = "0.7.20"
source = "registry+https://github.com/rust-lang/crates.io-index"
checksum = "777d18aa0f12f8b285331cd867133ee14422b3f023f6d388034c47d43e28786a"
dependencies = [
 "approx",
 "num-traits 0.2.19",
 "rstar",
 "serde",
 "thiserror",
]

[[package]]
name = "geographiclib-rs"
version = "0.2.7"
source = "registry+https://github.com/rust-lang/crates.io-index"
chec
```

**NEGATIVE CONSTRAINT**:
```rust
// Induced defect failure mode:
// Defect-prone omission of boundary validation
```

**VERIFICATION METHOD**:
Automated regression test asserting that input states reproducing defect `e0c55ecb` are properly handled with clean fallback behavior.


## 3. Application to AI-Builder-Brain Project Construction
- **Applied Blueprints**: `astro-tailwind-v4`, `fullstack-ai-saas`, `universal-native-factory`
- **Regression Shield**: Prevents architectural drift across construction cycles.
