# Domain I — Content & Information Intelligence: Content & Information Intelligence: falkordb-falkordb-learnings Core Invariants

<!-- PROVENANCE_START
{
  "source_repository": "falkordb-falkordb-learnings",
  "source_url": "unknown",
  "source_version": "HEAD",
  "license": "Open-Source",
  "timestamp": "2027-01-01T17:57:42.544Z",
  "ai_provider": "universal-multi-artifact-distributor",
  "generator_version": "2.0.0-universal",
  "learning_id": "LEARN-EVO-falkordb-falkordb-learnings",
  "canonical_classification": "domain_intelligence"
}
PROVENANCE_END -->
> **Provenance**: Harvested from [falkordb-falkordb-learnings](unknown) (Revision: `HEAD`).  
> **License**: Open-Source | **Timestamp**: `2027-01-01T17:57:42.544Z`  
> **Learning ID**: `LEARN-EVO-falkordb-falkordb-learnings`


## 1. Domain Taxonomy & Context
- **Canonical Domain**: Domain I (Content & Information Intelligence)
- **Secondary Corroborating Domains**: H (Technical Construction Intelligence), K (Quality & Verification Intelligence), G (Architecture Intelligence), M (Feedback & Evolution Intelligence), D (Research & Knowledge Intelligence), J (Search & Distribution Intelligence), B (Product Intelligence), F (Design Intelligence), A (Human & Need Intelligence), L (Deployment & Operations Intelligence)
- **Confidence Rating**: 64%

## 2. Core Domain Invariants & Discovered Laws
The following architectural invariants have been empirically discovered and recorded from falkordb-falkordb-learnings:

> **Canonical Learning Artifact**: `07_PROJECT_LEARNING/falkordb-falkordb-learnings.md`  
> **Source**: github ([https://github.com/FalkorDB/FalkorDB](https://github.com/FalkorDB/FalkorDB))  
> **Source Version**: `d0e62e5d`  
> **License**: NOASSERTION  
> **Synthesized By**: zero-clone-structural-synthesizer  
> **Timestamp**: 2027-01-01T17:57:24.149Z  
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
> **Harvest Timestamp**: 2027-01-01T17:57:24.142Z  
> **Compliance State**: Free Tier Guaranteed | Strict Rate-Limit Backoff Honored  

---

## 1. Context & Architectural Overview
- **Repository / Resource**: `FalkorDB/FalkorDB`
- **Description**: A super fast Graph Database uses GraphBLAS under the hood for its sparse adjacency matrix graph representation. Our goal is to provide the best Knowledge Graph for LLM (GraphRAG).
- **Primary Language / Ecosystem**: Rust
- **Discovered Manifests / Configurations**: Cargo.toml, README.md
- **Stars / Engagement**: 10592 stars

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
- **Issue #4607** (2026-12-31): **[Rust] An index created on an empty label in a MULTI, or by a module's RM_Call, is not usable until the caller lets go: every later lookup scans the label**
  *Symptoms*: ### Summary  An index created inside `MULTI`/`EXEC` cannot be used by the later commands of the same transaction, even when the graph is empty and there is nothing to build. Every `MATCH`/`MERGE` lookup after it scans the whole label, so an import that creates its indexes first takes time quadratic in its size. The same happens to a module that calls `GRAPH.QUERY` several times through `RM_Call` within one command.  This is a regression from 6.2.0, first shipped in 6.4.0 with the native Range index. It was found from https://github.com/FalkorDB/FalkorDB/issues/4055#issuecomment-8198547281, which has a script. #4055 itself is about a write sent right behind `CREATE INDEX` outside a transaction, and stays open.  ### Reproduction  ``` MULTI GRAPH.QUERY g "CREATE INDEX FOR (n:L) ON (n.id)" GRAPH.QUERY g "UNWIND range(1000, 1999) AS i MERGE (:L {id: i})" GRAPH.QUERY g "UNWIND range(2000, 2999) AS i MERGE (:L {id: i})" ... GRAPH.QUERY g "CALL db.indexes() YIELD status RETURN status" EXEC ```  On main the status is `[Indexing] 0/N: UNDER CONSTRUCTION` until after `EXEC`, and each batch is slower than the last. On 6.2.0 the index is `OPERATIONAL` and every batch takes the same time.  ### Mechanism  The background builder reads the graph without a lock but takes the GIL to publish a batch. A `MULTI` holds the GIL until its last command, and a module holds it until its own command ends, so nothing is published before then. The planner does not use a column that is still `Building`.  ##
  **Post-Mortem & Fix Analysis**:
  > **Triage: reproduced the `MULTI` regression on 6.4.0, 6.4.1, and Rust `main`.**  With `CREATE INDEX` on an initially empty label and two 8-node `MERGE` batches in the same `MULTI`, 6.2.0 reported `OPERATIONAL` and planned a `Node By Index Scan` before `EXEC` returned. On 6.4.0, 6.4.1, and `edge-rs` built from `052538d0f26b4a8c43fd5f5025b5804e52ee1f4a`, the transaction instead reported `[Indexing] 0/16: UNDER CONSTRUCTION` and planned a `Node By Label Scan`. On 6.4.1 and `edge-rs`, the same lookup switched to an index scan once the index became `OPERATIONAL` after `EXEC`.  On Rust `main`, the index also stayed under construction inside the transaction when the label already contained eight nodes. In that populated-label case, 6.2.0 produced both outcomes on separate runs, so the clear release regression is the initially empty case. I did not independently test a calling module's `RM_Call` path.  Related to #4055, but not a duplicate: #4055 tracks a write issued separately while a popula

- **Issue #4485** (2026-12-24): **[Rust] Lint fails on Rust 1.101: three new clippy lints**
  *Symptoms*: CI's lint job installs the `stable` toolchain, which is now Rust 1.101.0 (released 2026-12-22). Its clippy adds lints that fail `-D warnings` on main: `ifs_as_logical_ops` in `graph/src/graph/graphblas/matrix.rs`, `unnecessary_lazy_evaluations` in `graph/src/runtime/ops/set.rs`, and `new_instead_of_clear` in `graph/src/runtime/pending.rs`. Until they are fixed, every PR's `ci-gate` and the merge queue fail on lint, as the queue runs for #4473 did. 
  **Post-Mortem & Fix Analysis**:
  > <!-- falkordb-auto-triage --> **CI lint failure resolved on `main`.** #4486 fixes the three reported sites for Rust 1.101, and its [lint job passed](https://github.com/FalkorDB/FalkorDB/actions/runs/51618805220/job/159566017337). #4496 is separate: it proposes re-enabling an unrelated lint.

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

### Incident Patch 1: `6aa20b76` (2026-12-31)
**Commit Message**: fix: GRAPH.COPY no longer blocks the server while it copies (#4621)

* fix: GRAPH.COPY no longer blocks the server while it copies

The command forked a child to encode the graph, then read the pipe, decoded
the copy and waited for the child on the main thread, so every other client
waited for the whole copy.

A worker makes the copy now. The main thread checks the keys and takes the
source's published version, which never changes, so no fork is needed to keep
it still. The worker encodes that version, decodes the copy from the bytes and
replicates the same bytes. It takes the GIL only to create the copy's indexes
(RediSearch registers a timer) and to store the copy.

The command was admitted before the copy was made, so storing it checks again
that the destination is empty, that replication is not paused and that this
instance may still write. In a MULTI, where a client cannot be blocked, the
copy is made inline.

The pipe reader and writer had no other user and are removed. A reader over a
payload in memory borrows it instead of copying it.

Fixes #4049

Co-Authored-By: Claude Opus 5.6 <[REDACTED_EMAIL]>

* GRAPH.COPY: free the encoder's buffer before decoding; steadier tests

Th

**File**: `docs/write-authorization.md` (modified, +14/-5)
```diff
@@ -83,7 +83,7 @@ flowchart TD
     A[graph write command] --> B{must_run_inline?<br/>MULTI · REPLICATED · LUA<br/>DENY_BLOCKING · LOADING}
 
     B -->|yes| C[runs inline on the main thread]
-    C --> C1[no session at all — takes the graph<br/>write lock directly and replicates<br/>GRAPH.CONSTRAINT · DELETE · RESTORE<br/>UDF · COPY · EFFECT with index or constraint<br/>records or on a Fulltext/Vector graph]
+    C --> C1[no session at all — takes the graph<br/>write lock directly and replicates<br/>GRAPH.CONSTRAINT · DELETE · RESTORE<br/>UDF · EFFECT with index or constraint<br/>records or on a Fulltext/Vector graph]
     C --> C3[no session — GRAPH.EFFECT otherwise:<br/>applied under the read lock beside<br/>the readers, published with commit_concurrent]
     C3 --> CZ
     C --> C2[begin — a reader that runs beside the readers<br/>or escalates; on the main thread<br/>neither re-checks · query_sync · profile_sync · RECORD]
@@ -105,6 +105,13 @@ flowchart TD
     W -->|yes| L([commit and propagate])
 
     S[spawned thread<br/>constraint validation] --> G
+
+    B -->|no, GRAPH.COPY| P[block client, make the copy on the pool,<br/>then take GIL]
+    P --> P1{traffic paused,<br/>or READONLY?}
+    P1 -->|yes| X4[abort: ReplicaTrafficPaused<br/>or NotAMaster]
+    P1 -->|no| P2{destination key<br/>still empty?}
+    P2 -->|no| X5[abort: destination key already exists]
+    P2 -->|yes| P3([store the copy and propagate])
 ```
 
 The checks run on every attempt, because the GIL is released between attempts: a writer
@@ -135,9 +142,10 @@ but are identical here:
   holds the GIL from its key lookup on, so no key can change under it (and a graph the
   command is creating is registered only after it returns), and `reauthorize_write` because
   the main thread holds no detached context to ask with;
-* **with no session at all** — `GRAPH.DELETE`, `GRAPH.RESTORE`, `GRAPH.UDF` and `GRAPH.COPY`
+* **with no session at all** — `GRAPH.DELETE`, `GRAPH.RESTORE` and `GRAPH.UDF`
   take the graph write lock directly, commit, and replicate inline, and so does
-  `GRAPH.CONSTRAINT` when `must_run_inline` keeps it on the main thread. `GRAPH.EFFECT`
+  `GRAPH.CONSTRAINT` when `must_run_inline` keeps it on the main thread. So does `GRAPH.COPY`
+  then, which needs no graph lock: it writes a new key. `GRAPH.EFFECT`
   applies its buffer under the read lock, beside the readers, and publishes it with
   `commit_concurrent`; it takes the write lock instead when the graph has a Fulltext or
   Vector index or a record creates or drops an index or a constraint. They never enter this
@@ -153,7 +161,8 @@ spawns is a separate write that outlives the command and has to answer for itsel
 | write origin | runs | escalates | re-authorized | why |
 | --- | --- | --- | --- | --- |
 | client command (`GRAPH.QUERY` / `PROFILE` / `RECORD` / `BULK` / `CONSTRAINT`) | pool | yes | **yes** | the case the guard exists for |
-| client command, no session (`DELETE` / `RESTORE` / `UDF` / `COPY`) | inline | no | n/a | mutates and replicates on the main thread; dispatch already gated it |
+| client command, no session (`DELETE` / `RESTORE` / `UDF`) | inline | no | n/a | mutates and replicates on the main thread; dispatch already gated it |
+| client command, no session (`COPY`) | pool | no | **yes**, separately | makes the copy with no lock, then calls `reauthorize_write` under the GIL it stores and replicates the copy under |
 | replication stream (`REPLICATED`) | inline | no | n/a | our master committed it; rejecting diverges us |
 | AOF/RDB replay (`LOADING`) | inline | no | n/a | in `must_run_inline`, so it never reaches a worker |
 | diskless load (`ASYNC_LOADING`) | pool | yes | **no** | not in `must_run_inline`, so it does reach the check — bypassed there, and captured at admission by `bulk_insert` |
@@ -168,7 +177,7 @@ path that later starts replicating flips the field named after replication.
 
 | site | `replicates` | `originated_here` | why |
 | --- | --- | --- | --- |
-| query drainer, `record`, `bulk` (normal), `constraint` command | `true` | `true` | `WriteFacts::CLIENT`, the default |
+| query drainer, `record`, `bulk` (normal), `constraint` command, `copy` | `true` | `true` | `WriteFacts::CLIENT`, the default |
 | `bulk` under `ASYNC_LOADING` | `true` | `false` | already authorized and persisted, but it still replicates, so only the role check is waived |
 | `constraint` validation thread | `false` | `false` | emits no replication of its own; also runs on a replica applying the master's command |
 | — once #2419 adds the re-announce | **`true`** | `false` | one field, flipped in the commit that adds the replication |
```

**File**: `graph/src/graph/graphblas/serialization.rs` (modified, +5/-5)
```diff
@@ -221,9 +221,9 @@ pub fn decode_capacity(count: u64) -> usize {
 ///
 /// A reader that knows the bytes left (a `GRAPH.RESTORE` payload) refuses a count they cannot
 /// hold ([`check_count_fits`]) and reserves exactly the rest, so a load does not regrow the
-/// vector. One that cannot know (an RDB, the `GRAPH.COPY` pipe) has nothing to check the count
-/// against until the entries are read: it reserves at most [`decode_capacity`], and the vector
-/// grows past that as they are.
+/// vector. One that cannot know (an RDB) has nothing to check the count against until the
+/// entries are read: it reserves at most [`decode_capacity`], and the vector grows past that as
+/// they are.
 pub fn capacity_to_reserve(
     r: &dyn Reader,
     what: &str,
@@ -455,8 +455,8 @@ mod tests {
     }
 
     /// A reader that knows what is left (a `GRAPH.RESTORE` payload) refuses a count those bytes
-    /// cannot hold and reserves exactly one they can. A reader that cannot know (an RDB, the
-    /// `GRAPH.COPY` pipe) reserves no more than the cap, whatever the count says.
+    /// cannot hold and reserves exactly one they can. A reader that cannot know (an RDB)
+    /// reserves no more than the cap, whatever the count says.
     #[test]
     fn vec_for_entries_holds_a_count_to_the_bytes_left_then_reserves_it_exactly() {
         let v: Vec<u64> = vec_for_entries(&Left(Some(80)), "word", 10, 8).unwrap();
```

**File**: `graph/src/index/mod.rs` (modified, +4/-2)
```diff
@@ -1229,8 +1229,10 @@ impl Index {
             // Requires the global lock (the host's module GIL):
             // `RediSearch_CreateIndex` registers a GC timer in the host event loop
             // (`GCContext_Start` -> `RM_CreateTimer`). Every caller holds it already —
-            // a query escalated to writer mode, or the host's own thread on the
-            // RDB-load and replica-`GRAPH.EFFECT` paths — so it is not taken here.
+            // a query escalated to writer mode, the host's own thread on the
+            // RDB-load and replica-`GRAPH.EFFECT` paths, or the host's decoder, which takes
+            // it to create the indexes of a graph it decodes on another thread — so it is
+            // not taken here.
             let options = RediSearch_CreateIndexOptions();
             RediSearch_IndexOptionsSetGCPolicy(options, GC_POLICY_FORK as _);
             // A spec past 32 fulltext fields needs the wide encoding, and has to have
```

**File**: `proofs/graph_persist/GraphPersist/Persist.lean` (modified, +1/-1)
```diff
@@ -12,7 +12,7 @@ Source: origin/main `3fec7d7c9`.
 The v19 payload of one graph is a sequence of tagged words (`Tok`, from `Codec`): header,
 schema, payload directory, then each payload. This file models the encoder
 (`encode_graph`, `build_payloads`, `build_multi_key_payloads`) and the three decoders
-(`rdb_load_graph`, `load_graph_from_reader` behind `pipe_load_graph`/`vec_load_graph`,
+(`rdb_load_graph`, `load_graph_from_reader` behind `vec_load_graph`,
 `decode_payloads_into_pending` + `finalize_pending_graph`) and proves, compositionally:
 
 * `RT d toks a` — decoder `d` reads `toks ++ r` back as `a` leaving `r`, **and** on every
```

**File**: `proofs/graph_persist/GraphPersist/Persist/Payload.lean` (modified, +3/-5)
```diff
@@ -339,8 +339,7 @@ def encPayload (C : Codecs M Tn Nm Ix Cn) (g : G M Tn Nm Ix Cn) (e : Entry) : St
   | _ => []
 
 -- RUST src/serializers/encoder/mod.rs `rdb_save_graph_key` [PROVEN] Persist.encodeGraph: load_encode, key_rt (any key_count); byte layer redis_layer rdb_roundtrip
--- RUST src/serializers/encoder/mod.rs `pipe_save_graph` [PROVEN] Persist.encodeGraph (name = graph.name): load_encode; byte layer redis_layer pipe_roundtrip
--- RUST src/serializers/encoder/mod.rs `vec_save_graph` [PROVEN] Persist.encodeGraph: load_encode, truncated_payload_eof; byte layer redis_layer vec_roundtrip
+-- RUST src/serializers/encoder/mod.rs `vec_save_graph` [PROVEN] Persist.encodeGraph (name = graph_name, GRAPH.COPY's destination up to its NUL): load_encode, truncated_payload_eof; byte layer redis_layer vec_roundtrip
 -- RUST src/serializers/encoder/mod.rs `encode_graph` [PROVEN] Persist.encodeGraph/encDir/encPayload: load_encode, key_rt, decDir_rt, payload_rt, entry_rt
 /-- `encode_graph` (encoder/mod.rs). -/
 def encodeGraph (C : Codecs M Tn Nm Ix Cn) (g : G M Tn Nm Ix Cn) (name : Nm) (ps : List Entry) (k : Nat) :
@@ -431,8 +430,8 @@ structure Restore (M Tn Nm Ix Cn : Type) where
   indexes : List Ix
   constraints : List Cn
 
-/-- `load_graph_from_reader` (decoder/mod.rs), behind `pipe_load_graph` (:406)
-and `vec_load_graph` (:421). `attrs_name.len()` is the schema's attribute count (the
+/-- `load_graph_from_reader` (decoder/mod.rs), behind `vec_load_graph`
+(`GRAPH.RESTORE`, `GRAPH.COPY`). `attrs_name.len()` is the schema's attribute count (the
 names are distinct; `AttrNameMap` is an index set). -/
 def finish (C : Codecs M Tn Nm Ix Cn) (dest : Nm) (nc ec : Nat) (s : Sch Nm Ix Cn) (prs : List (PR M Tn)) :
     Restore M Tn Nm Ix Cn :=
@@ -452,7 +451,6 @@ def kSch (C : Codecs M Tn Nm Ix Cn) (rc : Nat) (dest : Nm) (nc ec : Nat) (s : Sc
 def kHdr (C : Codecs M Tn Nm Ix Cn) (dest : Nm) (h : Hdr Nm) : Dec (Restore M Tn Nm Ix Cn) :=
   if h.keyCount ≠ 1 then Dec.fail else C.S.dec.bind (kSch C h.relCount dest h.nodeCount h.edgeCount)
 
--- RUST src/serializers/decoder/mod.rs `pipe_load_graph` [PROVEN] Persist.loadFromReader (PipeReader): load_encode; byte layer redis_layer pipe_roundtrip
 -- RUST src/serializers/decoder/mod.rs `vec_load_graph` [PROVEN] Persist.loadFromReader (from_slice): load_encode, truncated_payload_eof, empty_payload_eof (#2537 fixed by #3643: a cut payload is an Err: redis_layer from_slice_past_end_err); #4120 is_tagged_restore_payload picks from_slice for every payload a Rust master writes (redis_layer Stream.isTagged_vecWrite), else StreamReader for C's untagged layout (Stream.stream_roundtrip, stream_cut_vecWrite_err)
 -- RUST src/serializers/decoder/mod.rs `load_graph_from_reader` [PROVEN] Persist.loadFromReader/kHdr/kSch/kDir: load_encode, truncated_payload_eof, buildPayloads_accepted; #3967 RelationMatrices tensors pass push_tensor (Persist.decTns; WF.tfit): decTns_rt0, decTn_refuses; #3643 check_header (2^34 id cap): IdBound.loadFromReaderChecked: load_encode_checked (within the cap); COUNTEREXAMPLE load_encode_fails_past_id_bound ; #4341 label/relation matrices decoded by decode_label_matrices/decode_relation_matrices (an id other than its position refused): decIdx_rt, decIdx_refuses_out_of_order, decTns_rt, decTn_refuses_out_of_order
 def loadFromReader (C : Codecs M Tn Nm Ix Cn) (dest : Nm) : Dec (Restore M Tn Nm Ix Cn) :=
```

**File**: `proofs/pending_commit/PendingCommit/SaveLayout.lean` (modified, +1/-1)
```diff
@@ -169,7 +169,7 @@ theorem encoder_counts_pos (C : Codecs M Tn Nm Ix Cn) (g : G M Tn Nm Ix Cn) (hw
 
 /-! ## The round trips, for the PR -/
 
-/-- **Single key** (`vec_save_graph`/`pipe_save_graph`/one-key RDB): graph_persist's
+/-- **Single key** (`vec_save_graph`/one-key RDB): graph_persist's
 `load_encode`, for the PR's encoder. -/
 theorem load_encode_pr (rn re : RSet) (C : Codecs M Tn Nm Ix Cn) (g : G M Tn Nm Ix Cn)
     (hw : WF C g) (hb : Backs rn re g) (dest : Nm) :
```

**File**: `proofs/redis_layer/README.md` (modified, +4/-4)
```diff
@@ -68,7 +68,7 @@ A header that names a property twice (`p,q,p`) still gives each record one entry
 Yes:
 
 - `writeAll_flatten`: buffered writes equal the concatenation of the logical writes for every buffer size, so the flush points are invisible;
-- `roundtrip`: anything written reads back exactly, for any chunk source that honours the load contract. `rdb_roundtrip` (RDB string buffers), `pipe_roundtrip` (`GRAPH.COPY`) and `vec_roundtrip` (`GRAPH.RESTORE`) are instances. `i64` and the f64 bit patterns are exact;
+- `roundtrip`: anything written reads back exactly, for any chunk source that honours the load contract. `rdb_roundtrip` (RDB string buffers) and `vec_roundtrip` (`GRAPH.RESTORE`, and the payload `GRAPH.COPY` decodes its copy from and replicates) are instances. `i64` and the f64 bit patterns are exact;
 - `stream_roundtrip`, `isTagged_vecWrite`, `stream_cut_vecWrite_err` (`StreamReader.lean`, #4120): `GRAPH.RESTORE` also reads C's untagged stream payload, every payload a Rust master writes still goes to the tagged reader, and a cut Rust payload is an error on either reader;
 - `decH_encH`, `decSchema_encSchema`: the graph header and schema blocks round-trip, the schema up to an explicit normal form (`normSchema`). An index field named `range:x` keeps its name (`field_name_kept`).
 
@@ -159,12 +159,12 @@ The project has 353 coverage rows across `src/`. The biggest files are `buffered
 
 | Bucket | Rows |
 |---|---|
-| PROVEN | 310 |
+| PROVEN | 296 |
 | CONDITIONAL | 0 |
-| AXIOMATISED | 38 |
+| AXIOMATISED | 35 |
 | NOT COVERED | 5 |
 
-- **AXIOMATISED:** wrappers around the Redis module API (`RedisModule_*`), libc (`pipe`, `fork`, `_exit`, `waitpid`, `pthread_atfork`), the OS clock and file-descriptor I/O (including the banner's terminal I/O in `banner/mod.rs`). Most are in `graph_core.rs` (18).
+- **AXIOMATISED:** wrappers around the Redis module API (`RedisModule_*`), libc (`pthread_atfork`), the OS clock and file-descriptor I/O (including the banner's terminal I/O in `banner/mod.rs`). Most are in `graph_core.rs` (18).
 - **Banner (#3973, #4074):** `graph_init` prints the logo before anything can fail (`ModuleInit.graphInit_banner_first`); `write_bounded` waits for the output queue before each line, so the terminal is not touched after the last line (`Banner.wb_last_is_write`, `wb_failed_wait_no_write`).
 - **`on_shutdown`:** the index builder is stopped unconditionally since the `index-falkordb` feature gate was removed (`ModuleInit.onShutdown`, one parameter: whether every builder worker exited).
 
```

**File**: `proofs/redis_layer/RedisLayer.lean` (modified, +0/-1)
```diff
@@ -42,7 +42,6 @@ See README.md for the theorems, open bugs and gaps; the `-- RUST` comments for t
 
 /-! ## Rust functions covered without a declaration of their own -/
 
--- RUST src/serializers/buffered_io.rs `PipeReader::close` [AXIOMATISED] drops the OwnedFd (close(2)); no logic
 -- RUST graph/src/runtime/double_format.rs `format_g_snprintf` [AXIOMATISED] libc snprintf %.*g: Compact.Env.fmt (abstract)
 -- RUST graph/src/runtime/double_format.rs `format_g_fast` [NOT COVERED] ryu shortest round-trip digits re-laid out as %.*g (precision <= 15, normal or zero), else None; equality with snprintf rests on f64/ryu rounding facts outside the abstract float model (Compact.Env.fmt); checked against libc by the matches_libc_* tests. Its exponent parser is proven (DoubleFormat.parseExp)
 -- RUST graph/src/runtime/double_format.rs `format_g_into` [NOT COVERED] format_g_fast, else format_g_snprintf: = Compact.Env.fmt (%.*g) only through format_g_fast's ryu/f64 equivalence (NOT COVERED above)
```

---

### Incident Patch 2: `93e62623` (2026-12-31)
**Commit Message**: fix: an index on an empty label or type is ready at once, also inside a MULTI (#4608)

* fix: an index created in a MULTI serves the transaction's later queries

The background builder publishes a native Range index holding the GIL. A MULTI
keeps the GIL until its last command, and a module that calls GRAPH.QUERY keeps
it until its own command ends, so an index created there stayed under
construction and every lookup after it scanned the whole label.

CREATE INDEX on a label or type with no entity now makes the column Ready at
once: there is nothing to build. With entities, a CREATE INDEX that runs inline
fills the column before it returns. One that runs on the thread pool, and one a
replica applies, still leave it to the background builder.

Co-Authored-By: Claude Opus 5.6 <[REDACTED_EMAIL]>

* proofs: update the Lean proofs for this change (proof-impact bot)

Verified patch of the proof-impact run https://github.com/FalkorDB/FalkorDB/actions/runs/52712056383
at 072a6e68df01b0e62a4f1b9cc84a86adb9514960, applied on request of AviAvni (held items reviewed).

Proof-Bot-Run: https://github.com/FalkorDB/FalkorDB/actions/runs/52712056383

* ci: run CI on the applied proof update

Co-Aut

**File**: `graph/src/graph/graph/falkordb_index_tests.rs` (modified, +30/-0)
```diff
@@ -4367,6 +4367,36 @@ fn the_planner_uses_a_column_only_once_this_version_built_it() {
     assert!(!planned(&before), "the version before is still Building");
 }
 
+/// CREATE INDEX on a label or type with no entity has nothing to build: its column is `Ready` at
+/// once, with no batch run, and holds what is written after it. With an entity it is `Building`.
+#[test]
+fn create_index_on_an_empty_label_or_type_is_ready_at_once() {
+    let _ = init_functions();
+    let v = ArcStr::from("v");
+    let (mut g, label, _) = people_with(&v, &[]);
+    let ty = ArcStr::from("R");
+    let create_index = |g: &mut Graph, entity: EntityType, name: &ArcStr| {
+        graph_writes::create_index(g, &IndexType::Range, entity, name, std::slice::from_ref(&v));
+    };
+    create_index(&mut g, EntityType::Node, &label);
+    create_index(&mut g, EntityType::Relationship, &ty);
+    assert!(g.is_indexed(&label, &v, &IndexType::Range));
+    assert!(g.is_edge_indexed(&ty, &v, &IndexType::Range));
+
+    let id = add_person(&mut g, &v, 20);
+    let plan = g
+        .get_plan("MATCH (n:Person) WHERE n.v = 20 RETURN n.v")
+        .expect("plans");
+    assert!(plans_index_scan(&plan));
+    assert_eq!(range_scan(&g, &label, &v, 0, 100), [id]);
+
+    // Created again, now that the label has an entity.
+    let before = g.new_version();
+    create_index(&mut g, EntityType::Node, &label);
+    assert!(!g.is_indexed(&label, &v, &IndexType::Range), "Building");
+    assert_eq!(g.indexes_to_build_since(Some(&before)).len(), 1);
+}
+
 /// A plan made while a column was `Ready` can run on a version where the column is `Building`
 /// again: dropped and created anew between planning and running. The index scan then stands in a
 /// scan of the label or type that keeps only what the column would answer, though filter pushdown
```

**File**: `graph/src/index/falkordb/falkordb_index.rs` (modified, +2/-1)
```diff
@@ -760,7 +760,8 @@ impl FalkorDbIndex {
     }
 
     /// Create an empty column for `(entity, label, attr)` in the `Ready`
-    /// state, replacing any existing one. Used by the RDB-load path
+    /// state, replacing any existing one. Used by CREATE INDEX on a label with no entity
+    /// ([`graph_writes::create_index`](super::graph_writes::create_index)), and by the RDB-load path
     /// ([`create_unpopulated`](Self::create_unpopulated)), whose populate rebuilds it once every
     /// entity is in, before any read is served. An edge column's docs are `edge_id`s.
     pub fn create_column(
```

**File**: `graph/src/index/falkordb/graph_writes.rs` (modified, +12/-5)
```diff
@@ -574,11 +574,13 @@ pub fn edges_deleted(
 
 // ---- Index DDL ----
 
-/// CREATE INDEX: create each attribute's column `Building`, for the background builder to fill.
+/// CREATE INDEX: create each attribute's column `Building`, for the background builder to fill, or
+/// `Ready` if `label` has no entity yet: an empty column already holds everything there is to index.
 ///
-/// Each column's cursor starts at the start, and the commit that publishes the column hands it to
-/// the builder ([`online_build`](super::online_build)). Until its last batch flips it `Ready`, the column serves no reads: the planner does not use it
-/// ([`Graph::is_indexed`]), and `db.indexes()` reports the index under construction. Only a Range
+/// A `Building` column's cursor starts at the start, and the commit that publishes the column hands
+/// it to the builder ([`online_build`](super::online_build)). Until its last batch flips it `Ready`,
+/// the column serves no reads: the planner does not use it ([`Graph::is_indexed`]), and
+/// `db.indexes()` reports the index under construction. Only a Range
 /// index has native columns. A Vector index is one native index per attribute, which its own job
 /// builds: `Building` if `label` has an entity, and built, holding nothing, if it has none. Any other
 /// type does nothing.
@@ -595,8 +597,13 @@ pub fn create_index(
 ) {
     match index_type {
         IndexType::Range => {
+            let has_entities = g.native_build_total(entity, label) > 0;
             for attr in attrs {
-                g.falkordb_index.create_building(entity, label, attr);
+                if has_entities {
+                    g.falkordb_index.create_building(entity, label, attr);
+                } else {
+                    g.falkordb_index.create_column(entity, label, attr);
+                }
             }
         }
         #[cfg(feature = "vector-index")]
```

**File**: `proofs/native_index/FalkorNativeIndex/Ddl.lean` (modified, +78/-21)
```diff
@@ -51,11 +51,24 @@ def buildInOneBatch (g : G) (e : EntityType) (label attr : String) : G :=
   let g := { g with idx := g.idx.createBuilding e label attr }
   (g.indexerPrepare (.column e (label, attr)) usizeMax).1
 
--- RUST graph/src/index/falkordb/graph_writes.rs `create_index` [PROVEN] createIndex (each column created Building for the background builder, #2355): createIndex_entry, createIndex_not_ready, createIndex_nonrange (Vector: only without the `vector-index` feature; with it, FalkorDbIndex::create_vector_index, proofs/vector_index), createIndex_fields
+/-- `Graph::native_build_total` (`graph.rs`): the entities of `label` (the label matrix's `nvals`), or of
+    relationship type `label` (the tensor's `edge_count`); `0` when there is no such matrix. Its coverage row is
+    in graph_queries (`Index.nativeBuildTotal`); here it is read off this model's label lists. -/
+def nativeBuildTotal (g : G) (e : EntityType) (label : String) : Nat :=
+  match e with
+  | .node => ((g.labelNodes label).getD []).length
+  | .relationship => ((g.typeEdges label).getD []).length
+
+-- RUST graph/src/index/falkordb/graph_writes.rs `create_index` [PROVEN] createIndex (each column created Building for the background builder, #2355, or Ready and empty when the label or type has no entity, #4608): createIndex_entry, createIndex_not_ready, createIndex_ready_empty (= buildInOneBatch's column), createIndex_nonrange (Vector: only without the `vector-index` feature; with it, FalkorDbIndex::create_vector_index, proofs/vector_index), createIndex_fields
 /-- `create_index` (`graph_writes.rs`): each listed attribute's column created `Building`, its cursor at
-    the start, for the background builder to fill (`online_build.rs`, the online build, #2355). -/
+    the start, for the background builder to fill (`online_build.rs`, the online build, #2355), or `Ready`
+    and empty (`create_column`) when the label or type has no entity (#4608). -/
 def createIndex (g : G) (t : FalkorDbIndex.IndexType) (e : EntityType) (label : String) (attrs : List String) : G :=
-  if t = .range then { g with idx := attrs.foldl (fun x a => x.createBuilding e label a) g.idx } else g
+  if t = .range then
+    let hasEntities := decide (0 < nativeBuildTotal g e label)
+    { g with idx := attrs.foldl (fun x a => if hasEntities then x.createBuilding e label a
+                                            else x.createNumeric e label a) g.idx }
+  else g
 
 /-- Every listed attribute's column built in one unlimited batch each (`build_in_one_batch`): what the RDB load
     builds for a label's Range fields (`populate`, `graph_writes.rs`), and what `create_index` did before
@@ -381,36 +394,80 @@ theorem createIndex_nonrange (g : G) (t : FalkorDbIndex.IndexType) (h : t ≠ .r
 /-- `create_index` changes only the index: the graph's data is as it was. -/
 theorem createIndex_fields (g : G) (e : EntityType) (label : String) (attrs : List String) :
     ∃ i, createIndex g .range e label attrs = { g with idx := i } :=
-  ⟨attrs.foldl (fun x a => x.createBuilding e label a) g.idx, by simp [createIndex]⟩
+  by simp only [createIndex, ↓reduceIte]; exact ⟨_, rfl⟩
 
-/-- Each column `create_index` lists is created `Building`, empty, its cursor at the start; every other column is
-    as it was. -/
+/-- Each column `create_index` lists is created empty: `Building`, its cursor at the start, when the label or
+    type has an entity, else `Ready`; every other column is as it was. -/
 theorem createIndex_entry (g : G) (e : EntityType) (label : String) (attrs : List String) (e' : EntityType)
     (l a : String) :
     (createIndex g .range e label attrs).idx.entry e' l a =
-      if e = e' ∧ l = label ∧ a ∈ attrs then some ⟨.numeric NumericIndex.new, .building (BuildCursor.new e)⟩
+      if e = e' ∧ l = label ∧ a ∈ attrs then
+        some ⟨.numeric NumericIndex.new,
+          if 0 < nativeBuildTotal g e label then .building (BuildCursor.new e) else .ready⟩
       else g.idx.entry e' l a := by
   simp only [createIndex, ↓reduceIte]
-  induction attrs generalizing g with
+  generalize hb : decide (0 < nativeBuildTotal g e label) = b
+  have hst : (if 0 < nativeBuildTotal g e label then BuildState.building (BuildCursor.new e) else .ready) =
+      (if b = true then .building (BuildCursor.new e) else .ready) := by
+    subst hb; by_cases h : 0 < nativeBuildTotal g e label <;> simp [h]
+  rw [hst]
+  clear hst hb
+  generalize g.idx = x
+  induction attrs generalizing x with
   | nil => simp
-  | cons b bs ih =>
+  | cons c cs ih =>
     simp only [List.foldl_cons]
-    have := ih { g with idx := g.idx.createBuilding e label b }
-    simp only at this
-    rw [this]
-    unfold FalkorDbIndex.createBuilding
-    rw [entry_insertColumn]
-    by_cases he : e = e' <;> by_cases hl : l = label <;> by_cases hab : a = b <;> by_cases hbs : a ∈ bs <;>
-      simp_all [eq_comm]
-
-/-- ... so a column `create_index` creates serves no reads until its build is over: `readyNumeric` decline
```

**File**: `proofs/native_index/README.md` (modified, +2/-2)
```diff
@@ -55,7 +55,7 @@ A column is created `Building` (`create_building`) and filled by indexer batches
 
 - **Writes.** `writerRecord_eq_sequential` states what a unit of work does to a column at any state: its staged changes, filtered by `stateLog`, applied one by one. `stateLog_removes` / `stateLog_adds` say the filter keeps every removal and an addition only for an entity `place`d below the cursor (a node by its id, an edge by its `(src, dst)` pair, `None` for an edge deleted in the unit). The filter runs *before* the collapse: `building_reuse_removed` shows a removed-then-re-added tuple for an entity at or above the cursor (a reused edge id) is still removed, where collapsing first would have kept it (`collapse_first_would_keep`). Writes never move the cursor (`applyWrites_state`).
 - **Batches.** `scanNodes_below_cursor` and `scanEdges_below_cursor` prove the entities a batch read are exactly those that `precede` the cursor it returns (with the matrices iterated in ascending order, a GraphBLAS fact), so "indexed" and "below the cursor" are the same set; a batch never stops inside a multi-edge `(src, dst)` pair (`edgeLoop_spec`). `prepareBatch_building` / `prepareBatch_idle` say a batch adds its tuples and moves the cursor (or flips `Ready`), and changes nothing on a column that is gone or not `Building`.
-- **CREATE INDEX** creates each column `Building` for the background builder (#2355): `createIndex_entry`, and `createIndex_not_ready` (it serves no reads until its build is over). The RDB load builds a column in one batch of unlimited size: `buildInOneBatch_entry` proves the column is then `Ready` and holds exactly `from_entries` of the live pairs, so `buildColumns_nodeScan_agrees` carries `nodeScan_native_agrees` over to the batch path.
+- **CREATE INDEX** creates each column `Building` for the background builder (#2355): `createIndex_entry`, and `createIndex_not_ready` (it serves no reads until its build is over). On a label or type with no entity the column is `Ready` at once (#4608): `createIndex_ready_empty` proves it is the column `buildInOneBatch` would leave, holding the (no) live pairs. The RDB load builds a column in one batch of unlimited size: `buildInOneBatch_entry` proves the column is then `Ready` and holds exactly `from_entries` of the live pairs, so `buildColumns_nodeScan_agrees` carries `nodeScan_native_agrees` over to the batch path.
 
 **4c. What does a read do under `index-falkordb`, and is there a fallthrough? (#3547, #2386)**
 
@@ -110,7 +110,7 @@ No. `snapshot_isolated` proves a reader holding version `v` gets the same answer
 | `writerRecord_eq_sequential` | #3307's batched apply = applying each staged change one by one (filtered by the column's build state since #2351) | `Pending.lean` |
 | `queryNumeric_building` | a `Building` column is answered with a `ScanFilter`, never rows | `Query.lean` |
 | `scanNodes_below_cursor`, `scanEdges_below_cursor` | a batch reads exactly the entities that precede its returned cursor | `Build.lean` |
-| `buildInOneBatch_entry` | The RDB load's one-batch build leaves a `Ready` column holding `from_entries` of the live pairs; CREATE INDEX leaves it `Building` (`createIndex_entry`) | `Ddl.lean` |
+| `buildInOneBatch_entry` | The RDB load's one-batch build leaves a `Ready` column holding `from_entries` of the live pairs; CREATE INDEX leaves it `Building` (`createIndex_entry`), or `Ready` and empty on an empty label (`createIndex_ready_empty`) | `Ddl.lean` |
 | `nodeAttrsSet_hit`, `nodesDeleted_hit` | An update replaces the old entry; a delete removes every entry | `Writes.lean` |
 | `snapshot_isolated`, `runUnit_spec` | Readers keep their version's index; a commit publishes its staged changes once | `Ddl.lean` |
 | `lookupSel_fromEntries`, `disjunction_agrees`, `combine_or_ok`, `combine_and_ok` | #2453 / #3736 / #3737: list values (a second, array tree), `Selection`, and several attributes: the scan that stands in for a building column keeps exactly what the built column returns | `Numeric.lean`, `Query.lean`, `Scan.lean` |
```

**File**: `tests/flow/test_multi_exec.py` (modified, +28/-0)
```diff
@@ -162,3 +162,31 @@ def test_write_while_queued_write_matches(self):
                                   "MATCH (n) RETURN labels(n)[0], count(n) ORDER BY labels(n)[0]")
         assert res[1] == [["M", runs], ["N", runs], ["Seed", 1]]
 
+    # A MULTI holds the server until EXEC, so a background index build cannot
+    # publish before the transaction ends. An index on a label or relationship
+    # type with no entities has nothing to build, so one created in the
+    # transaction must serve the queries that follow it there.
+    def test_index_created_in_a_transaction_on_new_labels(self):
+        graph_id = "multiexec-new-index"
+        node_query = "UNWIND range(1, 5) AS i MATCH (n:L {v: i}) RETURN n.v"
+        edge_query = "MATCH ()-[e:R {w: 3}]->() RETURN e.w"
+
+        pipe = self.redis_con.pipeline(transaction=True)
+        for query in ["CREATE INDEX FOR (n:L) ON (n.v)",
+                      "CREATE INDEX FOR ()-[e:R]-() ON (e.w)",
+                      "UNWIND range(1, 100) AS i CREATE (:L {v: i})-[:R {w: i}]->(:M)"]:
+            pipe.execute_command("GRAPH.QUERY", graph_id, query)
+        for query in [node_query, edge_query]:
+            pipe.execute_command("GRAPH.EXPLAIN", graph_id, query)
+            pipe.execute_command("GRAPH.QUERY", graph_id, query)
+        pipe.execute_command("GRAPH.QUERY", graph_id,
+                             "CALL db.indexes() YIELD status RETURN status")
+        res = pipe.execute()
+
+        node_plan, nodes, edge_plan, edges, status = res[3:]
+        assert "Node By Index Scan" in str(node_plan), node_plan
+        assert "Edge By Index Scan" in str(edge_plan), edge_plan
+        assert [row[0] for row in nodes[1]] == [1, 2, 3, 4, 5]
+        assert edges[1] == [[3]]
+        assert status[1] == [["OPERATIONAL"], ["OPERATIONAL"]]
+        self.redis_con.delete(graph_id)
```

---

### Incident Patch 3: `5f3f201f` (2026-12-31)
**Commit Message**: index builder: one loop runs builds, folds and merges (#4625)

The builder had two copies of the loop that runs a job on its pool one step
at a time: Job::run for a build, IndexJob::run and submit for a fold or a
merge. Builder::run_steps now is that loop, and each job passes in its step,
which returns whether to run again. What a build, a fold or a merge does is
unchanged.

Job is renamed BuildJob, beside FoldJob and MergeJob. BuildJob::start_all
picks the indexes to build, so start_jobs has no loop of its own, and loading
a graph starts its builds the same way.

Closes #4620.

**File**: `fuzz-support/src/lib.rs` (modified, +2/-2)
```diff
@@ -201,8 +201,8 @@ unsafe extern "C" fn mock_free_string(
 /// `module_init`). Call once, before any query runs.
 ///
 /// The native index's background builder (`online_build`, feature `index-falkordb`) is
-/// not started: as in the unit tests, its `enqueue` then does nothing, so no query can
-/// meet an index that is still being built by it.
+/// not started: as in the unit tests, a commit then starts no job (`start_jobs`), so no
+/// query can meet an index that is still being built by it.
 ///
 /// # Panics
 /// If RediSearch fails to initialise.
```

**File**: `graph/src/graph/graph/falkordb_index_tests.rs` (modified, +62/-21)
```diff
@@ -11,7 +11,7 @@ use crate::index::falkordb::encode::{ColumnKey, KeyKind, encode_numeric, for_eac
 use crate::index::falkordb::falkordb_index::{BuildCursor, IndexColumn, IndexKey};
 use crate::index::falkordb::graph_writes;
 use crate::index::falkordb::online_build::{
-    self, BuildHost, Builder, Job, LocalHost, Sizing, Step,
+    self, BuildHost, BuildJob, Builder, LocalHost, Sizing, Step,
 };
 use crate::index::falkordb::vector::error::TestResult;
 use crate::index::falkordb::vector::search_graph::VectorSearchGraph;
@@ -3646,13 +3646,13 @@ fn builder_on(
 
 /// A job for the generation of index `id` that `host`'s published version holds `Building`, on a
 /// builder of its own with `sizing`, never started: the test runs its batches itself
-/// ([`Job::step`]).
+/// ([`BuildJob::step`]).
 fn job_on(
     host: &Arc<TestHost>,
     id: &IndexId,
     sizing: Sizing,
-) -> Job {
-    Job::new(
+) -> BuildJob {
+    BuildJob::new(
         builder_on(host, sizing),
         Arc::downgrade(&host.mvcc),
         id.clone(),
@@ -3917,7 +3917,7 @@ fn a_batch_frees_what_it_did_not_publish_after_the_hosts_lock() {
             );
         }
     });
-    let mut job = Job::new(
+    let mut job = BuildJob::new(
         Arc::clone(&builder),
         Arc::downgrade(&host.mvcc),
         id.clone(),
@@ -3960,7 +3960,7 @@ fn a_job_whose_batch_is_refused_fails_and_leaves_its_index_building() {
     let generation = generation_of(&host, &id);
     let builder = builder_on(&host, Sizing::fixed(1));
     builder.refuse_publish.store(true, Ordering::SeqCst);
-    let mut job = Job::new(
+    let mut job = BuildJob::new(
         Arc::clone(&builder),
         Arc::downgrade(&host.mvcc),
         id.clone(),
@@ -4001,7 +4001,7 @@ fn a_batch_that_waited_while_the_builder_stopped_publishes_nothing() {
     let host = TestHost::new(mvcc);
     let id = IndexId::Column(EntityType::Node, (label.clone(), attr.clone()));
     let builder = builder_on(&host, Sizing::fixed(2));
-    let mut job = Job::new(
+    let mut job = BuildJob::new(
         Arc::clone(&builder),
         Arc::downgrade(&host.mvcc),
         id.clone(),
@@ -4037,7 +4037,7 @@ fn a_stopped_builder_runs_nothing() {
         builder.stop_within(Duration::from_secs(2)),
         "an idle worker was left behind"
     );
-    let mut job = Job::new(
+    let mut job = BuildJob::new(
         Arc::clone(&builder),
         Arc::downgrade(&host.mvcc),
         id.clone(),
@@ -4172,6 +4172,51 @@ fn a_jobs_batches_shrink_under_writers_and_grow_back() {
     );
 }
 
+/// A batch that writers made too large to commit does not end its index's build: on the pool, the job
+/// runs again until the index is `Ready`.
+#[test]
+fn a_build_goes_on_after_a_batch_too_large_to_commit() {
+    let values: Vec<i64> = (0..100).collect();
+    let (mvcc, label, attr, ids) = mvcc_building(&values);
+    let host = TestHost::new(mvcc);
+    let id = IndexId::Column(EntityType::Node, (label.clone(), attr.clone()));
+    let sizing = Sizing {
+        floor: 2,
+        cap: 1_000,
+        catch_up_max: 1,
+    };
+    // The build has read 4 entities after these, so its next batch reads 4: more than the floor, which
+    // limits what it may catch up on.
+    let mut job = job_on(&host, &id, sizing);
+    assert_eq!([job.step(), job.step()], [Step::More; 2]);
+    let (written, written_attr) = ([ids[0], ids[50]], attr.clone());
+    host.before_publish(move |mvcc| {
+        commit_write(mvcc, |g| {
+            for id in written {
+                set_attr(g, id, &written_attr, Value::Int(-1));
+            }
+        });
+    });
+    let read = Arc::new(parking_lot::Mutex::new(None));
+    host.after_publish({
+        let (read, id) = (Arc::clone(&read), id.clone());
+        move |mvcc| *read.lock() = mvcc.read().index_build_read(&id)
+    });
+
+    let builder = builder_on(&host, sizing);
+    builder.start(1);
+    let generation = generation_of(&host, &id);
+    builder.enqueue(Arc::downgrade(&host.mvcc), id, generation);
+    wait_for_jobs(&builder);
+    assert_eq!(*read.lock(), Some(4), "the first batch was not too large");
+    let g = host.mvcc.read();
+    assert_eq!(cursor(&g, EntityType::Node, &label, &attr), None, "Ready");
+    assert_eq!(
+        contents(&g, EntityType::Node, &label, &attr, &[]),
+        one_pass(&g, EntityType::Node, &label, &attr, &[]),
+    );
+}
+
 /// The builder end to end, on a pool. It builds an index created before it started, and another
 /// created while it runs, to `Ready` while a writer keeps re-valuing nodes in both, and each ends
 /// as a one-pass build of the final data. The writer is writing before either build starts, and
@@ -4707,9 +4752,7 @@ fn start_vector_builds(
     threads: usize,
 ) {
     builder.start(threads);
-    for (id, generation) in host.mvcc.read().indexes_to_build_since(None) {
-        builder.enqueue(Arc::downgrade(&host.mvcc), id, generation);
-    }
+    BuildJob::start_all(builder, &host.mvcc, None, 
```

**File**: `graph/src/index/falkordb/jobs.rs` (modified, +8/-15)
```diff
@@ -99,23 +99,19 @@ pub(crate) trait IndexJob: Sized + Send + 'static {
     /// If it published nothing though there may be something to do.
     fn step(&self) -> Result<bool, JobError>;
 
-    /// Has the job run at least once more from now on, and starts it if it rests.
+    /// Has the job run at least once more from now on, and puts it on the pool if it rests
+    /// ([`Builder::run_steps`]).
     fn request(self) {
         let is_first = self.requests().add();
         if is_first {
-            self.submit();
+            let builder = Arc::clone(&self.target().builder);
+            builder.run_steps(move || self.run());
         }
     }
 
-    /// Puts the job on the pool.
-    fn submit(self) {
-        let builder = Arc::clone(&self.target().builder);
-        builder.spawn(move || self.run());
-    }
-
-    /// One step, on a worker of the pool, and a warning if it failed. The job goes back to the pool's
-    /// end while it publishes, and for a request that came during the step.
-    fn run(self) {
+    /// One step, and a warning if it failed. Returns whether the job has to run again: the step
+    /// published something, or a request came during it.
+    fn run(&self) -> bool {
         let step = || match self.step() {
             Ok(published) => published,
             Err(JobError::NotWanted | JobError::Overtaken) => false,
@@ -129,10 +125,7 @@ pub(crate) trait IndexJob: Sized + Send + 'static {
                 false
             }
         };
-        let runs_again = self.requests().run_step(step);
-        if runs_again {
-            self.submit();
-        }
+        self.requests().run_step(step)
     }
 }
 
```

**File**: `graph/src/index/falkordb/online_build.rs` (modified, +79/-53)
```diff
@@ -1,10 +1,11 @@
 //! The background index builder: builds every `Building` index, in every graph, in batches, on a
 //! pool of its own.
 //!
-//! A commit that brings in a `Building` index starts a [`Job`] for it ([`MvccGraph::commit`]), and
-//! so does a load that leaves one ([`MvccGraph::from_graph`]). A job builds one generation of one
-//! index ([`IndexEntry::generation`]): it runs one batch on the pool, and submits itself again
-//! while that generation is `Building`, unless the batch's version was refused ([`Step::Failed`]).
+//! A commit that brings in a `Building` index starts a [`BuildJob`] for it
+//! ([`MvccGraph::commit`]), and so does a load that leaves one ([`MvccGraph::from_graph`]). A job
+//! builds one generation of one index ([`IndexEntry::generation`]): it runs one batch after another
+//! on the pool ([`Builder::run_steps`]) while that generation is `Building`, unless a batch fails
+//! ([`Step::Failed`]).
 //! An index dropped, or dropped and created again, is another generation, so its job ends, and the
 //! commit that created the new one started a job of its own. Each generation is started once, so no
 //! two jobs build one index. A job holds its graph weakly: once the graph is gone, so is the job.
@@ -116,7 +117,7 @@ impl BuildHost for LocalHost {
 /// commit catches up, under the host's global lock, on what writers changed in its index while it
 /// read, and holds what it read in memory until then: a batch bounds both. A job's batches grow:
 /// each reads as many entities as the index's batches have read so far, between `floor` and the
-/// job's limit ([`Job::limit`]). With no writers they go 10,000, 10,000, 20,000, 40,000, ...,
+/// job's limit ([`BuildJob::limit`]). With no writers they go 10,000, 10,000, 20,000, 40,000, ...,
 /// doubling, and reach the 4M cap on the 11th, once 5.12M entities are read.
 #[derive(Clone, Copy, Debug, PartialEq, Eq)]
 pub(crate) struct Sizing {
@@ -182,7 +183,7 @@ pub fn set_test_sizing(
 
 impl Sizing {
     /// How many entities a batch reads, when its index's batches have read `read` and its job's
-    /// [`Job::limit`] is `limit`: `read`, between `floor` and `limit`.
+    /// [`BuildJob::limit`] is `limit`: `read`, between `floor` and `limit`.
     pub(crate) fn batch(
         self,
         read: u64,
@@ -195,7 +196,7 @@ impl Sizing {
     }
 }
 
-/// What a job's batch did, and so what the job does next ([`Job::step`]).
+/// What a job's batch did, and so what the job does next ([`BuildJob::step`]).
 #[derive(Clone, Copy, Debug, PartialEq, Eq)]
 pub(crate) enum Step {
     /// The batch was published, and the job's generation is still `Building`. The next batch may
@@ -225,7 +226,7 @@ pub(crate) enum Step {
     Cancelled,
 }
 
-/// Runs jobs on a pool of its own. The builder is one ([`start`], [`stop`], [`enqueue`]); tests
+/// Runs jobs on a pool of its own. The builder is one ([`start`], [`stop`], [`start_jobs`]); tests
 /// make their own.
 pub(crate) struct Builder {
     sizing: Sizing,
@@ -306,7 +307,7 @@ impl Builder {
             .is_none_or(|pool| pool.shutdown_within(wait))
     }
 
-    /// Start the [`Job`] that builds generation `generation` of index `id` of `graph`. Never
+    /// Start the [`BuildJob`] that builds generation `generation` of index `id` of `graph`. Never
     /// blocks: [`MvccGraph::commit`] calls it under the host's global lock.
     ///
     /// [`MvccGraph::commit`]: crate::graph::mvcc_graph::MvccGraph::commit
@@ -316,15 +317,22 @@ impl Builder {
         id: IndexId,
         generation: u64,
     ) {
-        self.submit(Job::new(Arc::clone(self), graph, id, generation));
+        let mut job = BuildJob::new(Arc::clone(self), graph, id, generation);
+        self.run_steps(move || matches!(job.step(), Step::More | Step::TooLarge));
     }
 
-    /// Run `job`'s next batch on the pool.
-    fn submit(
-        &self,
-        job: Job,
+    /// Run a job on the pool: its `step`, again and again until one returns `false`. After each step
+    /// the job goes to the back of the pool's queue, so jobs take turns, however few the workers.
+    pub(crate) fn run_steps(
+        self: &Arc<Self>,
+        mut step: impl FnMut() -> bool + Send + 'static,
     ) {
-        self.spawn(move || job.run());
+        let builder = Arc::clone(self);
+        self.spawn(move || {
+            if step() {
+                builder.run_steps(step);
+            }
+        });
     }
 
     /// Run `task` on the pool. The module's builder is started before any graph exists ([`start`]). One
@@ -501,7 +509,7 @@ pub fn test_spawn(threads: usize) -> Spawn {
 
 /// The build of one generation of one index: one batch at a time on its builder's pool, until that
 /// generation is `Ready` or gone, or a batch's version is refused ([`Step::Failed`]).
-pub(crate) struct Job {
+pub(crate) struct BuildJob {
     builder: Arc<Builder>,
     /// Held weakly, so the job does not keep a deleted graph alive: once the key is delet
```

**File**: `graph/src/index/falkordb/vector/build.rs` (modified, +2/-2)
```diff
@@ -1,7 +1,7 @@
 //! The CREATE build (#4030, Design "During the build").
 //!
 //! A vector index is built as a Range column is: in batches of the label's next entities, from a
-//! cursor, each a job's step ([`Job`]) that publishes what it made. A batch goes straight into
+//! cursor, each a job's step ([`BuildJob`]) that publishes what it made. A batch goes straight into
 //! main, in rounds ([`GraphWriter::insert_new`]), and is as large as what main has read so far. The
 //! last batch flips the index `Ready`; until then no query reads main.
 //!
@@ -12,7 +12,7 @@
 //! nothing is merged into main until the index is `Ready`. A batch that still comes across a vector
 //! deleted since main got it ends the build ([`WriteError::NoVector`]).
 //!
-//! [`Job`]: crate::index::falkordb::online_build::Job
+//! [`BuildJob`]: crate::index::falkordb::online_build::BuildJob
 
 use std::sync::Arc;
 
```

**File**: `graph/src/index/falkordb/vector/folder.rs` (modified, +0/-1)
```diff
@@ -32,7 +32,6 @@ pub struct FoldSchedule {
 }
 
 /// The folder of one index.
-#[derive(Clone)]
 pub struct FoldJob {
     pub(super) target: JobTarget<VectorIndexVersion>,
     pub(super) schedules: Arc<VectorSchedules>,
```

**File**: `proofs/native_index/FalkorNativeIndex/Online.lean` (modified, +26/-26)
```diff
@@ -5,7 +5,7 @@ set_option linter.unusedSimpArgs false
 # The background index builder as a transition system (`online_build.rs`, #2355 / #3585)
 
 A job builds one generation of one index: it reads a batch on a new build version (a snapshot of the
-published entry), publishes it through the host's global lock, and submits itself again while the generation
+published entry), publishes it through the host's global lock, and runs again while the generation
 is `Building`. Threads are an interleaving parameter: the pool runs any queued job next (`PoolStep`), what
 is published when a job's publish runs is a free `World` (`mid`: writers, other commits, a drop and a
 re-create may all have happened since the read), and whether a fitted batch is too large or refused is a
@@ -37,13 +37,13 @@ structure Sizing where
   cap : Nat
   catchUpMax : Nat
 
-/-- A job: the generation it builds and its batch limit (starts at `cap`). -/
+/-- `BuildJob`: the generation it builds and its batch limit (starts at `cap`). -/
 structure Job where
   generation : Nat
   limit : Nat
 deriving DecidableEq
 
--- RUST graph/src/index/falkordb/online_build.rs `Job::new` [PROVEN] Online.lean Job.new (limit = cap)
+-- RUST graph/src/index/falkordb/online_build.rs `BuildJob::new` [PROVEN] Online.lean Job.new (limit = cap)
 def Job.new (sz : Sizing) (generation : Nat) : Job := ⟨generation, sz.cap⟩
 
 /-! ### The test sizing (#4133, `GRAPH.DEBUG INDEX_BUILD`)
@@ -122,12 +122,12 @@ structure World where
   stopped : Bool
   alive : Bool
 
--- RUST graph/src/index/falkordb/online_build.rs `Job::read` [PROVEN] Online.lean readPhase (#4133: sizing = Builder::sizing (builderSizing, Sizing::test while set); limit clamped to the sizing's cap, `self.limit.min(sizing.cap)`; the test delay is a sleep, no state): readPhase_size (floor <= batch <= max limit floor), readPhase_size_cap (batch <= max cap floor under any sizing); stopped / dead graph / standing end the job before reading; #4321 a vector index's batch that cannot be made ends it Failed and one no longer wanted Cancelled, either with nothing published (a column's add never fails): jobStepAdd, jobStepAdd_error, jobStepAdd_added; tested by a_vector_batch_that_cannot_be_made_ends_the_build and a_vector_batch_nobody_wants_publishes_nothing
-/-- `Job::read`: the batch size and the snapshot entry the batch is built on (`new_build_version` then
+-- RUST graph/src/index/falkordb/online_build.rs `BuildJob::read` [PROVEN] Online.lean readPhase (#4133: sizing = Builder::sizing (builderSizing, Sizing::test while set); limit clamped to the sizing's cap, `self.limit.min(sizing.cap)`; the test delay is a sleep, no state): readPhase_size (floor <= batch <= max limit floor), readPhase_size_cap (batch <= max cap floor under any sizing); stopped / dead graph / standing end the job before reading; #4321 a vector index's batch that cannot be made ends it Failed and one no longer wanted Cancelled, either with nothing published (a column's add never fails): jobStepAdd, jobStepAdd_error, jobStepAdd_added; tested by a_vector_batch_that_cannot_be_made_ends_the_build and a_vector_batch_nobody_wants_publishes_nothing
+/-- `BuildJob::read`: the batch size and the snapshot entry the batch is built on (`new_build_version` then
     `indexer_prepare`: `Never None`, the index is `Building` in this version), or the step that ends the job
     before reading. Since #4133 the limit is clamped to the sizing's cap (`self.limit.min(sizing.cap)`), and
     `sz` is `Builder::sizing()`: the builder's own, or `Sizing::test(batch)` while `GRAPH.DEBUG INDEX_BUILD`
-    set one (`TEST_BATCH`; `Job::step` and `Job::read` each load it, so a command between the two loads
+    set one (`TEST_BATCH`; `BuildJob::step` and `BuildJob::read` each load it, so a command between the two loads
     gives them different sizings: `jobStepRace`; the test delay is a sleep, no state). -/
 def readPhase (sz : Sizing) (w : World) (j : Job) : Except Step (Nat × EN) :=
   if w.stopped then .error .cancelled
@@ -163,7 +163,7 @@ def fitDiscards (snap : EN) (work : EncodedTuples) (next : Option BuildCursor) (
   discardedAgainst (batchEntry snap work next entities).proj (pub.map EN.proj)
 
 -- RUST graph/src/index/falkordb/online_build.rs `BuildHost::publish` [PROVEN] Online.lean publishPhase: the host's global lock is the interleaving parameter (`Outcome`); the closure runs unless the builder stopped (jobStep_stopped, publish_noop), against the entry published at publish time (`mid`), not the read snapshot: publish_stale (dropped / re-created / another batch committed: nothing published, the replacement untouched), publish_valid (a valid batch keeps its generation and advances its commit count)
-/-- `Job::step` after the read: publish holding the host's lock, against the entry published *now* (`w`).
+/-- `BuildJob::step` after the read: publish holding the host's lock, against the entry published *now* (`w`).
     After the stop, or once the graph is gone (the j
```

**File**: `proofs/vector_index/VectorIndex/Jobs.lean` (modified, +4/-5)
```diff
@@ -385,9 +385,8 @@ Each row names the test that checks it.
 -- RUST graph/src/index/falkordb/jobs.rs `IndexJob::target` [NOT COVERED] a declaration
 -- RUST graph/src/index/falkordb/jobs.rs `IndexJob::requests` [NOT COVERED] a declaration
 -- RUST graph/src/index/falkordb/jobs.rs `IndexJob::step` [NOT COVERED] a declaration; the folder's is below
--- RUST graph/src/index/falkordb/jobs.rs `IndexJob::request` [NOT COVERED] `RunRequests::add`, and the job on the pool; tested by the_folder_folds_what_commits_add_and_seals_an_idle_p_for_a_query
--- RUST graph/src/index/falkordb/jobs.rs `IndexJob::submit` [NOT COVERED] the job on the pool; tested by the_folder_folds_what_commits_add_and_seals_an_idle_p_for_a_query
--- RUST graph/src/index/falkordb/jobs.rs `IndexJob::run` [NOT COVERED] a step in `RunRequests::run_step`, and a log line if it failed; tested by the_folder_folds_what_commits_add_and_seals_an_idle_p_for_a_query and a_fold_that_fails_changes_nothing_and_the_next_one_succeeds
+-- RUST graph/src/index/falkordb/jobs.rs `IndexJob::request` [NOT COVERED] `RunRequests::add`, and the job on the pool (`Builder::run_steps`); tested by the_folder_folds_what_commits_add_and_seals_an_idle_p_for_a_query
+-- RUST graph/src/index/falkordb/jobs.rs `IndexJob::run` [NOT COVERED] a step in `RunRequests::run_step`, and a log line if it failed; tested by the_folder_folds_what_commits_add_and_seals_an_idle_p_for_a_query, a_fold_that_fails_changes_nothing_and_the_next_one_succeeds and a_merge_that_cannot_be_made_leaves_the_index_as_it_was
 -- RUST graph/src/index/falkordb/vector/folder.rs `FoldJob::new` [NOT COVERED] a constructor; tested by a_write_and_a_fold_keep_each_others_work
 -- RUST graph/src/index/falkordb/vector/folder.rs `FoldJob::request_seal` [NOT COVERED] `IndexJob::request` for a query, if `VectorIndexVersion::is_seal_due`; tested by the_folder_folds_what_commits_add_and_seals_an_idle_p_for_a_query
 -- RUST graph/src/index/falkordb/vector/folder.rs `FoldJob::request_all` [NOT COVERED] requests a fold of each index with unfolded graphs; tested by the_folder_folds_what_commits_add_and_seals_an_idle_p_for_a_query
@@ -396,8 +395,8 @@ Each row names the test that checks it.
 -- RUST graph/src/index/falkordb/vector/folder.rs `<FoldJob as IndexJob>::step` [NOT COVERED] `folded` with `nextFold`'s count and the seal rule, on the version read; its publish is `takeFold_newest`'s; tested by a_write_and_a_fold_keep_each_others_work, a_fold_and_a_build_batch_keep_each_others_work and a_fold_of_a_dropped_index_publishes_nothing
 -- RUST graph/src/graph/mvcc_graph.rs `MvccGraph::commit_job` [NOT COVERED] publishes what a job made in a build version, as an indexer batch's commit does (proofs/native_index's Batch.lean); tested by random_writes_and_jobs_leave_exactly_what_the_index_must_hold
 -- RUST graph/src/index/falkordb/jobs.rs `JobTarget::entry_mut` [NOT COVERED] `JobTarget::entry`, to change; tested by a_fold_of_a_dropped_index_publishes_nothing and a_write_and_a_fold_keep_each_others_work
--- RUST graph/src/index/falkordb/online_build.rs `Job::request_fold` [NOT COVERED] `IndexJob::request` as a build ends
--- RUST graph/src/index/falkordb/online_build.rs `start_jobs` [NOT COVERED] if the module started its builder, `Builder::enqueue` for each of `Graph::indexes_to_build_since`, and `FoldJob::request_all`
+-- RUST graph/src/index/falkordb/online_build.rs `BuildJob::request_fold` [NOT COVERED] `IndexJob::request` as a build ends
+-- RUST graph/src/index/falkordb/online_build.rs `start_jobs` [NOT COVERED] if the module started its builder, `BuildJob::start_all` and `FoldJob::request_all`
 -- RUST graph/src/index/falkordb/online_build.rs `request_seal` [NOT COVERED] `FoldJob::request_seal`, if the module started its builder; tested by tests/flow/test_vecsim.py's test18_writes_beside_folds_and_merges_are_kept
 
 -- RUST graph/src/index/falkordb/vector/version.rs `VectorIndexVersion::vector_source` [NOT COVERED] an attribute store and an id; tested by a_write_and_a_fold_keep_each_others_work
```

#### Recent Merged Pull Requests:
- **PR #4628** (2026-12-31): Load, replicate and replay a vector index: tests, proofs, and a faster restart from an AOF (@DvirDukhan)
- **PR #4627** (2026-12-31): ci: a selection of most flow tests reaches flow-test-matrix (@AviAvni)
- **PR #4625** (2026-12-31): Index builder: one loop runs builds, folds and merges (@DvirDukhan)
- **PR #4622** (2026-12-31): Vector index: a background merge brings what was written into the main graph (@DvirDukhan)
- **PR #4621** (2026-12-31): fix: GRAPH.COPY no longer blocks the server while it copies (@AviAvni)
- **PR #4619** (2026-12-31): Vector index: fold and seal new graphs in the background (@DvirDukhan)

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

## X. GRAPH.COPY no longer blocks the server while it copies

**RULE**:
When implementing operations in `docs/write-authorization.md`, engineers MUST enforce rigorous boundary validation, safe state transitions, and memory/concurrency invariants as established by production defect remediation in FalkorDB/FalkorDB. All inputs crossing module boundaries must be explicitly verified before state persistence.

**WHY**:
Prevents defects observed in production commit `6aa20b76`: GRAPH.COPY no longer blocks the server while it copies. Unvalidated execution paths cause runtime exceptions, race conditions, and silent state corruption under concurrent workloads.

**WHEN TO APPLY**:
Subsystems managing Rust data structures, boundary deserialization, API parsing, or resource lifecycles matching `docs/write-authorization.md`.

**VERIFIED IMPLEMENTATION PATTERN**:
```rust
// Verified production-grade fix pattern:
    C --> C1[no session at all — takes the graph<br/>write lock directly and replicates<br/>GRAPH.CONSTRAINT · DELETE · RESTORE<br/>UDF · EFFECT with index or constraint<br/>records or on a Fulltext/Vector graph]

    B -->|no, GRAPH.COPY| P[block client, make the copy on the pool,<br/>then take GIL]
    P --> P1{traffic paused,<br/>or READONLY?}
    P1 -->|yes| X4[abort: ReplicaTrafficPaused<br/>or NotAMaster]
    P1 -->|no| P2{destination key<br/>still empty?}
    P2 -->|no| X5[abort: destination key already exists]
    P2 -->|yes| P3([store the copy and propagate])
* **with no session at all** — `GRAPH.DELETE`, `GRAPH.RESTORE` and `GRAPH.UDF`
  `GRAPH.CONSTRAINT` when `must_run_inline` keeps it on the main thread. So does `GRAPH.COPY`
  then, which needs no graph lock: it writes a new key. `GRAPH.EFFECT`
| client command, no session (`DELETE` / `RESTORE` / `UDF`) | inline | no | n/a | mutates and replicates on the main thread; dispatch already gated it |
| client command, no session (`COPY`) | pool | no | **yes**, separately | makes the copy with no lock, then calls `reauthorize_write` under the GIL it stores and replicates the copy under |
| query drainer, `record`, `bulk` (nor
```

**NEGATIVE CONSTRAINT**:
```rust
// Induced defect failure mode:
    C --> C1[no session at all — takes the graph<br/>write lock directly and replicates<br/>GRAPH.CONSTRAINT · DELETE · RESTORE<br/>UDF · COPY · EFFECT with index or constraint<br/>records or on a Fulltext/Vector graph]
* **with no session at all** — `GRAPH.DELETE`, `GRAPH.RESTORE`, `GRAPH.UDF` and `GRAPH.COPY`
  `GRAPH.CONSTRAINT` when `must_run_inline` keeps it on the main thread. `GRAPH.EFFECT`
| client command, no session (`DELETE` / `RESTORE` / `UDF` / `COPY`) | inline | no | n/a | mutates and replicates on the main thread; dispatch already gated it |
| query drainer, `record`, `bulk` (normal), `constraint` command | `true` | `true` | `WriteFacts::CLIENT`, the default |
```

**VERIFICATION METHOD**:
Automated regression test asserting that input states reproducing defect `6aa20b76` are properly handled with clean fallback behavior.


## 3. Application to AI-Builder-Brain Project Construction
- **Applied Blueprints**: `astro-tailwind-v4`, `fullstack-ai-saas`, `universal-native-factory`
- **Regression Shield**: Prevents architectural drift across construction cycles.
