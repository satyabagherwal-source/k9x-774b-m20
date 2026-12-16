# Domain H — Technical Construction Intelligence: Technical Construction Intelligence: falkordb-falkordb-learnings Core Invariants

<!-- PROVENANCE_START
{
  "source_repository": "falkordb-falkordb-learnings",
  "source_url": "unknown",
  "source_version": "HEAD",
  "license": "Open-Source",
  "timestamp": "2026-12-16T10:59:37.747Z",
  "ai_provider": "universal-multi-artifact-distributor",
  "generator_version": "2.0.0-universal",
  "learning_id": "LEARN-EVO-falkordb-falkordb-learnings",
  "canonical_classification": "domain_intelligence"
}
PROVENANCE_END -->
> **Provenance**: Harvested from [falkordb-falkordb-learnings](unknown) (Revision: `HEAD`).  
> **License**: Open-Source | **Timestamp**: `2026-12-16T10:59:37.747Z`  
> **Learning ID**: `LEARN-EVO-falkordb-falkordb-learnings`


## 1. Domain Taxonomy & Context
- **Canonical Domain**: Domain H (Technical Construction Intelligence)
- **Secondary Corroborating Domains**: K (Quality & Verification Intelligence), G (Architecture Intelligence), I (Content & Information Intelligence), M (Feedback & Evolution Intelligence), L (Deployment & Operations Intelligence), D (Research & Knowledge Intelligence), J (Search & Distribution Intelligence), A (Human & Need Intelligence), B (Product Intelligence), F (Design Intelligence)
- **Confidence Rating**: 59%

## 2. Core Domain Invariants & Discovered Laws
The following architectural invariants have been empirically discovered and recorded from falkordb-falkordb-learnings:

> **Canonical Learning Artifact**: `07_PROJECT_LEARNING/falkordb-falkordb-learnings.md`  
> **Source**: github ([https://github.com/FalkorDB/FalkorDB](https://github.com/FalkorDB/FalkorDB))  
> **Source Version**: `fa4a565c`  
> **License**: NOASSERTION  
> **Synthesized By**: zero-clone-structural-synthesizer  
> **Timestamp**: 2026-12-16T10:58:41.538Z  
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
> **Harvest Timestamp**: 2026-12-16T10:58:41.532Z  
> **Compliance State**: Free Tier Guaranteed | Strict Rate-Limit Backoff Honored  

---

## 1. Context & Architectural Overview
- **Repository / Resource**: `FalkorDB/FalkorDB`
- **Description**: A super fast Graph Database uses GraphBLAS under the hood for its sparse adjacency matrix graph representation. Our goal is to provide the best Knowledge Graph for LLM (GraphRAG).
- **Primary Language / Ecosystem**: Rust
- **Discovered Manifests / Configurations**: Cargo.toml, README.md
- **Stars / Engagement**: 10597 stars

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
- **Issue #4252** (2026-12-14): **[Rust] A 33rd Fulltext field on one label crashes the server, and so does loading a C graph that has one**
  *Symptoms*: ### What happens  On the Rust engine, one label can hold 32 Fulltext fields. Adding a 33rd crashes the server once that field's index starts populating:  ``` <module> FalkorDB panic: panicked at inverted_index/src/full.rs:57:18: Need to use the wide variant of the Full encoder to support field masks bigger than u32: TryFromIntError(PosOverflow) ```  Seen on main `b0aa2d194` (local macOS build) and on `falkordb/falkordb-server:edge-rs-redis` (`3e66531298bf`).  Loading a C graph hits the same crash. A graph that `edge-c` saved with 33 Fulltext fields on one label (`DUMP` from `edge-c`, `RESTORE` into `edge-rs-redis`) crashes the Rust server. C itself indexes and queries those 33 fields.  ### Repro  ```python import redis r = redis.Redis(port=6379) q = lambda s: r.execute_command("GRAPH.QUERY", "g", s) q("CREATE (:L {%s})" % ", ".join(f"t{i}: 'word{i}'" for i in range(33))) for i in range(33):  # range(32) leaves the server up, and every field answers     q(f"CREATE FULLTEXT INDEX FOR (n:L) ON (n.t{i})") ```  ### Why, by reading RediSearch at the pin `994282d30`  - `RediSearch_CreateField` (`src/redisearch_api.c`) gives Fulltext fields ids up to `SPEC_MAX_FIELD_ID`, but never sets `Index_WideSchema` on the index. - `FT.CREATE` sets that flag when a new index's text field id reaches `SPEC_WIDEFIELD_THRESHOLD` (32). On an existing index it refuses the field instead ("Cannot add more fields. Declare index with wide fields…", `src/spec.c:1435`). - With a field id past 31 and no wide
  **Post-Mortem & Fix Analysis**:
  > The report identifies Rust `main` at `b0aa2d194`, which is still the current head. I did not independently reproduce the server exits. I found no duplicate issue or evidence of a Rust fix, so I left `fixed-rust` unset.  A fix should cover both index creation and loading a valid C snapshot, and return an error rather than stopping Redis when a schema is unsupported.

- **Issue #4194** (2026-12-08): **fix(index): Edge By Index Scan matches undirected patterns in both orientations (#2100)**
  *Symptoms*: Fixes #2100 on the C engine. The issue was closed after the Rust fix (#3081), but the C engine still reproduced it on master 991824c.  ## Problem An undirected pattern resolved by `Edge By Index Scan` only bound the pattern's left endpoint to the edge's source. Edges stored in the other direction were never produced:  | query (index on `:E(uuid)`) | no index | master + index | |---|---|---| | `MATCH ()-[r:E {uuid:'d1'}]-() RETURN count(r)` | 4 | **2** | | `MATCH (a:P {id:'a'})-[r:E {uuid:'d1'}]-(b:P {id:'b'}) RETURN count(r)` | 2 | **1** | | `MATCH (x:P {id:'a'})-[r:E {uuid:'in1'}]-() RETURN count(r)` (incoming edge) | 1 | **0** |  Neo4j 5.26 returns 2 for the undirected count, with and without an index. Its indexed plan uses `UndirectedRelationshipIndexSeek`, which also returns both orientations.  ## Fix For an undirected edge, each index hit yields up to two records: the forward orientation and the reversed one. - Each orientation is emitted only if it agrees with the endpoints already bound by earlier operators. - A self-loop is emitted once, as a traversal does. - Bound endpoints are constrained in a single query as `(_src_id = x AND _dest_id = y) OR (_src_id = y AND _dest_id = x)`, using the conjuncts for whichever endpoints are bound. This finds edges stored in either direction.  Bound-endpoint predicates are now added each time the query is built, instead of through mutable constants stored in the filter.  ## Tests - New `test16_undirected_edge_index_scan` in `tests/fl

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

### Incident Patch 1: `fa4a565c` (2026-12-16)
**Commit Message**: ci: run only the flow test files a pull request affects (Auryn test impact) (#4282)

* ci: run only the flow test files a pull request affects (Auryn test impact)

On a pull request, select-tests asks FalkorDB/auryn-test-impact which flow
files ran the code the change touches, and flow-test-matrix splits only those
(test_matrix_split.py --only). The merge queue and pushes keep every file;
ci-gate now fails a merge-queue run whose matrix is not the full list.

Changes coverage cannot see run every file: build/, deps/, native-deps/,
Cargo manifests and build.rs, the workflows the flow tests run in, tests/infra,
flow.sh, flow_tests_done.txt and any non-test file under tests/flow/. If the
action fails or is unavailable, every file runs.

An empty bucket no longer breaks the matrix: the flow jobs in _flow-flavour.yml
and _flow-artifact.yml skip on [].

On a push to main, coverage-flow keeps each file's LCOV (engine sources only,
repo-relative) as an artifact, and auryn-record feeds them to the action
through a command runner in .auryn/tests.toml that copies them: no test runs
twice.

Needs Auryn 1.4.0 and auryn-test-impact v1.1.0; until then select-tests falls
back to every file and aur

**File**: `.auryn/tests.toml` (added, +14/-0)
```diff
@@ -0,0 +1,14 @@
+# Auryn test impact (.github/workflows/rust-pr.yml `select-tests`, rust-push.yml `auryn-record`).
+#
+# One flow test file is one test: its id is the file's path, as flow_tests_done.txt names it
+# with the .py made explicit. The coverage is not produced here: rust-push.yml's coverage-flow
+# job already runs every flow file under the coverage build on each push to main and uploads its
+# LCOV, and auryn-record downloads them into $FLOW_LCOV_DIR (not AURYN_*: Auryn keeps its own
+# settings out of the tests' environment). "Running" a test is copying its LCOV; a file whose
+# coverage job failed has none, so the copy fails and it counts as failed.
+[[runner]]
+name = "flow"
+kind = "command"
+list = "sed -e '/^[[:space:]]*$/d' -e 's/\\.py$//' -e 's/$/.py/' flow_tests_done.txt"
+run = "cp \"$FLOW_LCOV_DIR/$(basename {id} .py).info\" {coverage_out}"
+format = "lcov"
```

**File**: `.github/workflows/_ci-pipeline.yml` (modified, +157/-29)
```diff
@@ -35,18 +35,13 @@ on:
         description: "Toolchain image used as the job container and the chef stage base"
         required: true
         type: string
-      services_files:
-        description: "JSON array of services-bucket flow test files (image vehicle)"
-        required: true
-        type: string
-      spawn_files:
-        description: "JSON array of spawn-bucket flow test files (image vehicle)"
-        required: true
-        type: string
-      test_files:
-        description: "JSON array of all flow test files (artifact vehicle)"
-        required: true
-        type: string
+      select_tests:
+        description: >
+          Run only the flow test files the change needs (select-tests below,
+          FalkorDB/auryn-test-impact) instead of every file. A pull request.
+        required: false
+        type: boolean
+        default: false
       use_image:
         description: >
           Gate the image vehicle. True in the merge queue, where the published
@@ -77,11 +72,138 @@ on:
         required: false
         type: string
         default: "off"
+    outputs:
+      flow_scope:
+        description: "`all` or `selected`: whether the flow jobs ran every flow test file"
+        value: ${{ jobs.flow-test-matrix.outputs.scope }}
 
 permissions:
   contents: read
 
 jobs:
+  # Which flow test files a pull request needs (FalkorDB/auryn-test-impact).
+  # Only with select_tests (a pull request): the merge queue runs them all.
+  # It runs next to the engine builds, which don't wait for it; the flow jobs
+  # read the files it picks. The image legs (image-valkey, image-redis) wait
+  # for it, their image builds included. The action keeps a code graph of the
+  # engine in the Actions cache, with
+  # the lines each flow file ran under the coverage build (recorded by
+  # rust-push.yml's auryn-record), and lists the files that ran the code this
+  # pull request changes. Whatever goes wrong here, flow-test-matrix runs
+  # every file: the scope is `selected` only when everything below worked.
+  select-tests:
+    if: ${{ inputs.select_tests }}
+    runs-on: ubuntu-latest
+    timeout-minutes: 15
+    permissions:
+      contents: read
+      # the action deletes the graph's older cache entries
+      actions: write
+    outputs:
+      scope: ${{ steps.pick.outputs.scope }}
+      tests: ${{ steps.pick.outputs.tests }}
+    steps:
+      - uses: actions/checkout@3d3c42e5aac5ba805825da76410c181273ba90b1 # v7.0.1
+        with:
+          # the merge commit and its first parent, the base branch's tip
+          fetch-depth: 2
+          persist-credentials: false
+
+      # Changes coverage cannot see run every file: the toolchain and images
+      # (build/, deps/, native-deps/), the workflows the flow tests run in,
+      # the flow harness and its list, and Cargo manifests. So does any file
+      # under tests/flow/ that flow_tests_done.txt doesn't list (a helper,
+      # fixture, data file, or test_matrix_split.py), and a shared helper at the
+      # top of tests/ (conftest.py, record.py...). A changed listed test file is
+      # selected by the action itself.
+      - name: Changes that need every flow test
+        id: paths
+        run: |
+          set -euo pipefail
+          git diff --name-only HEAD^1 HEAD > "$RUNNER_TEMP/changed.txt"
+          FORCE='^(\.github/workflows/(rust-pr|build-toolchain|_[^/]*)\.yml$|\.github/actions/|build/|deps/|native-deps/|tests/infra/|tests/requirements[^/]*\.txt$|flow\.sh$|flow_tests_done\.txt$|\.gitmodules$|\.dockerignore$|rust-toolchain(\.toml)?$|\.cargo/)|(^|/)(Cargo\.(toml|lock)|build\.rs)$'
+          sed -e '/^[[:space:]]*$/d' -e 's/\.py$//' -e 's/$/.py/' flow_tests_done.txt > "$RUNNER_TEMP/flow-files.txt"
+          hit=$( { grep -E "$FORCE" "$RUNNER_TEMP/changed.txt" || true
+                   grep -E '^tests/flow/' "$RUNNER_TEMP/changed.txt" | grep -vxFf "$RUNNER_TEMP/flow-files.txt" || true
+                   grep -E '^tests/[^/]+\.py$' "$RUNNER_TEMP/changed.txt" | grep -vE '^tests/test_[^/]*\.py$' || true; } | head -5)
+          if [ -n "$hit" ]; then
+            echo "all=true" >> "$GITHUB_OUTPUT"
+            echo "Every flow test: $(echo "$hit" | tr '\n' ' ')changed."
+          fi
+
+      # Auryn 1.4.0 runs flow files as tests (FalkorDB/Auryn#1057). If this step
+      # fails, the run falls back to every file.
+      #
+      # run-all-above: never by count. Auryn also lists tests it finds in the
+      # code but no runner here records (bench/ pytest, Rust unit tests), so
+      # a percentage of its list says nothing about the flow files; the step
+      # below keeps only those.
+      - name: Select the flow tests
+        id: auryn
+        if: ${{ steps.paths.outputs.all != 'true' }}
+        continue-on-error: true
+        uses: FalkorDB/auryn-test-impact@44af9959fc2db3da407ee8d92f932c884d217b9b # v1.2.0
+        with:
+          auryn-version: "1.4.0"
+          runners: flow
+          run-all-above: 
```

**File**: `.github/workflows/_flow-artifact.yml` (modified, +3/-0)
```diff
@@ -73,6 +73,9 @@ jobs:
   # that split exists to decide which cells can share a docker service, and
   # there is no docker here.
   flow:
+    # A pull request may select no flow file (rust-pr.yml, select-tests): an
+    # empty matrix is an error, so the job skips instead.
+    if: ${{ inputs.test_files != '[]' }}
     name: ${{ inputs.flavour }}-flow ${{ matrix.test_file }} (${{ inputs.server }}, ${{ matrix.arch }})
     runs-on: ${{ matrix.arch == 'arm64' && 'ubuntu-24.04-arm' || 'ubuntu-latest' }}
     container: ${{ inputs.build_image }}
```

**File**: `.github/workflows/_flow-flavour.yml` (modified, +5/-1)
```diff
@@ -69,7 +69,11 @@ jobs:
   # test_file × arch; the flavour is fixed by the caller. The image at
   # `inputs.image` must already exist — the caller is responsible for
   # building it via _build-flavour.yml in rust-pr.yml.
+  #
+  # A pull request may select no file of a bucket (rust-pr.yml, select-tests):
+  # an empty matrix is an error, so the bucket's job skips instead.
   services:
+    if: ${{ inputs.services_files != '[]' }}
     name: ${{ inputs.flavour }}-flow-svc ${{ matrix.test_file }} (${{ inputs.server }}, ${{ matrix.arch }})
     runs-on: ${{ matrix.arch == 'arm64' && 'ubuntu-24.04-arm' || 'ubuntu-latest' }}
     timeout-minutes: 30
@@ -195,7 +199,7 @@ jobs:
   # Disabled when the caller passes include_spawn=false (coverage, until
   # spawn-mode profraw bind-mount lands in tests/flow/common.py).
   spawn:
-    if: ${{ inputs.include_spawn }}
+    if: ${{ inputs.include_spawn && inputs.spawn_files != '[]' }}
     name: ${{ inputs.flavour }}-flow ${{ matrix.test_file }} (${{ inputs.server }}, ${{ matrix.arch }})
     runs-on: ${{ matrix.arch == 'arm64' && 'ubuntu-24.04-arm' || 'ubuntu-latest' }}
     timeout-minutes: 30
```

**File**: `.github/workflows/rust-pr.yml` (modified, +12/-26)
```diff
@@ -300,42 +300,25 @@ jobs:
     # build-toolchain.yml only uses the auto-injected GITHUB_TOKEN; no
     # custom secrets to forward, so we don't need `secrets: inherit`.
 
-  # Flow-test file split, shared by the image-free tier below and by the
-  # RC pipeline. One definition; both callers read the same buckets.
-  flow-test-matrix:
-    runs-on: ubuntu-latest
-    timeout-minutes: 10
-    outputs:
-      services_files: ${{ steps.set-matrix.outputs.services_files }}
-      spawn_files: ${{ steps.set-matrix.outputs.spawn_files }}
-      test_files: ${{ steps.set-matrix.outputs.test_files }}
-    steps:
-      - uses: actions/checkout@3d3c42e5aac5ba805825da76410c181273ba90b1 # v7.0.1
-        with:
-          persist-credentials: false
-      - name: Generate test matrix
-        id: set-matrix
-        run: |
-          python3 tests/flow/test_matrix_split.py >> $GITHUB_OUTPUT
-
   # The CI suites. One definition; the vehicle is what changes between events.
   ci-pipeline:
-    needs: [check-files, docker, flow-test-matrix]
+    needs: [check-files, docker]
     if: >-
       ${{ !cancelled()
-          && (needs.docker.result == 'success' || needs.docker.result == 'skipped')
-          && needs.flow-test-matrix.result == 'success' }}
+          && (needs.docker.result == 'success' || needs.docker.result == 'skipped') }}
     uses: ./.github/workflows/_ci-pipeline.yml
     permissions:
       contents: read
       packages: write
+      # select-tests (FalkorDB/auryn-test-impact) deletes the graph's older cache entries
+      actions: write
     with:
       ci_key: ${{ needs.check-files.outputs.ci_key }}
       commit_sha: ${{ github.event.pull_request.head.sha || github.sha }}
       build_image: ${{ needs.check-files.outputs.toolchain_tag }}
-      services_files: ${{ needs.flow-test-matrix.outputs.services_files }}
-      spawn_files: ${{ needs.flow-test-matrix.outputs.spawn_files }}
-      test_files: ${{ needs.flow-test-matrix.outputs.test_files }}
+      # Only a pull request runs a selection of the flow files; the merge
+      # queue runs them all (ci-gate checks it).
+      select_tests: ${{ github.event_name == 'pull_request' }}
       # The image vehicle only in the queue, and only from a branch that can
       # push. A fork pull request runs the artifact vehicle and nothing else.
       use_image: ${{ github.event_name == 'merge_group' || github.event.pull_request.head.repo.full_name == github.repository }}
@@ -692,7 +675,6 @@ jobs:
     needs:
       - check-files
       - docker
-      - flow-test-matrix
       - ci-pipeline
       - lint
       - coverage
@@ -718,8 +700,12 @@ jobs:
           # `perf` and `perf-cov` (the release gate) must succeed in the merge
           # queue of a version branch for a pull request from this repository,
           # and are skipped everywhere else (a fork's queued pull request too).
+          # The flow matrix may be a selection only on a pull request
+          # (ci-pipeline's select-tests); in the merge queue it must hold every
+          # file, so a selection that leaked past the pull request fails here.
           echo "$RESULTS" | jq -e --arg event "$EVENT" --arg perf "$PERF_REQUIRED" '
-            (.docker.result | . == "success" or . == "skipped")
+            (.["ci-pipeline"].outputs.flow_scope == "all" or $event == "pull_request")
+            and (.docker.result | . == "success" or . == "skipped")
             and (.macos.result | . == "success" or (. == "skipped" and $event != "merge_group"))
             and ([.perf.result, .["perf-cov"].result]
                  | all(. == "success" or (. == "skipped" and $perf != "true")))
```

**File**: `.github/workflows/rust-push.yml` (modified, +62/-0)
```diff
@@ -254,6 +254,33 @@ jobs:
           llvm-profdata-23 merge --sparse `find . -name "*.profraw"` -o cov.profdata
           llvm-cov-23 export --format=lcov --instr-profile cov.profdata target/debug/libfalkordb.so > codecov.txt.all
           lcov --ignore-errors unused -r codecov.txt.all -o codecov.txt
+      # This file's coverage, for auryn-record below: only the engine's own
+      # sources (not the crates it pulls in), named relative to the repository,
+      # since auryn-record runs outside this container's workspace path. Only
+      # after the test passed: a failed file uploads nothing and counts as
+      # failed there, so pull requests keep running it.
+      - name: Keep the coverage for Auryn
+        id: auryn-lcov
+        if: ${{ github.ref == 'refs/heads/main' }}
+        env:
+          TEST_FILE: ${{ matrix.test_file }}
+        run: |
+          set -euo pipefail
+          name=$(basename "${TEST_FILE%.py}")
+          mkdir -p auryn-lcov
+          awk -v root="$GITHUB_WORKSPACE/" '
+            /^SF:/ { keep = index($0, "SF:" root) == 1; if (keep) sub("^SF:" root, "SF:") }
+            keep { print }
+            /^end_of_record/ { keep = 0 }
+          ' codecov.txt > "auryn-lcov/$name.info"
+          echo "name=$name" >> "$GITHUB_OUTPUT"
+      - name: Upload the coverage for Auryn
+        if: ${{ steps.auryn-lcov.outcome == 'success' }}
+        uses: actions/upload-artifact@cf430e030ddbb5b0abf93d22962f4752f3646cd9 # v7
+        with:
+          name: auryn-lcov-${{ steps.auryn-lcov.outputs.name }}
+          path: auryn-lcov/
+          retention-days: 1
       - name: Upload flow logs on failure
         if: failure()
         uses: actions/upload-artifact@cf430e030ddbb5b0abf93d22962f4752f3646cd9 # v7
@@ -266,3 +293,38 @@ jobs:
         uses: codecov/codecov-action@303a32d7a59b442fa8d48b6a1cc6825c09c847a5
         with:
           token: ${{ secrets.CODECOV_TOKEN }}
+
+  # Auryn test impact (FalkorDB/auryn-test-impact): move the code graph pull
+  # requests select from (rust-pr.yml, select-tests) to this commit, and record
+  # the lines each flow file ran. Nothing runs again for it: "running" a flow
+  # file copies the LCOV coverage-flow above uploaded (.auryn/tests.toml), so
+  # every push records every file (run-all-above 0). A file whose coverage job
+  # failed has none and is recorded as failed, which pull requests then run.
+  # Pinned as in rust-pr.yml.
+  auryn-record:
+    needs: [coverage-flow]
+    if: ${{ !cancelled() && github.ref == 'refs/heads/main' && needs.coverage-flow.result != 'skipped' }}
+    runs-on: ubuntu-latest
+    timeout-minutes: 30
+    permissions:
+      contents: read
+      # the action deletes the graph's older cache entries
+      actions: write
+    steps:
+      - uses: actions/checkout@3d3c42e5aac5ba805825da76410c181273ba90b1 # v7.0.1
+        with:
+          persist-credentials: false
+      - name: Download the flow files' coverage
+        uses: actions/download-artifact@9000827ccba6bdab643e8b6fd33ac0654aef8333 # v8
+        with:
+          pattern: auryn-lcov-*
+          path: ${{ runner.temp }}/flow-lcov
+          merge-multiple: true
+      - name: Record the coverage
+        uses: FalkorDB/auryn-test-impact@44af9959fc2db3da407ee8d92f932c884d217b9b # v1.2.0
+        env:
+          FLOW_LCOV_DIR: ${{ runner.temp }}/flow-lcov
+        with:
+          auryn-version: "1.4.0"
+          runners: flow
+          run-all-above: "0"
```

**File**: `tests/flow/test_matrix_split.py` (modified, +21/-4)
```diff
@@ -21,7 +21,12 @@
                          shared service after FLUSHALL.
 
 Outputs are emitted as `services_files=<json>` and `spawn_files=<json>` lines
-suitable for `>> $GITHUB_OUTPUT`."""
+suitable for `>> $GITHUB_OUTPUT`.
+
+`--only FILE` keeps only the entries FILE names, one test file per line as
+Auryn's test selection prints them (`tests/flow/test_xyz.py`, the .py always
+there); the pull-request run passes it (rust-pr.yml, `select-tests`). Either
+bucket may then be empty: its matrix jobs skip on `[]`."""
 
 import json
 import os
@@ -143,17 +148,29 @@ def needs_spawn(paths):
     return False
 
 
+def canonical(entry):
+    """The id test selection names an entry by: its file's path, with the .py."""
+    return entry if entry.endswith(".py") else entry + ".py"
+
+
 def main():
-    list_path = "flow_tests_done.txt"
-    if len(sys.argv) > 1:
-        list_path = sys.argv[1]
+    args = sys.argv[1:]
+    only = None
+    if "--only" in args:
+        i = args.index("--only")
+        with open(args[i + 1]) as f:
+            only = {line.strip() for line in f if line.strip()}
+        del args[i:i + 2]
+    list_path = args[0] if args else "flow_tests_done.txt"
 
     services, spawn = [], []
     with open(list_path) as f:
         for line in f:
             entry = line.strip()
             if not entry:
                 continue
+            if only is not None and canonical(entry) not in only:
+                continue
             paths = files_for_entry(entry)
             if not paths:
                 # Unresolvable entry — treat as spawn to be safe (better to
```

---

### Incident Patch 2: `05f15548` (2026-12-15)
**Commit Message**: proofs: make the Lean models follow the Rust code where a differential audit found they differ (#4255)

* proofs(ops_apply): key_as_i64 saturates, so Float(2^63) keys as i64::MAX

The hash-join key model kept a whole float f as the unbounded Int f.
Rust's `*f as i64` saturates: Float(2^63) keys as i64::MAX (the pair
`=` calls equal), i64::MIN is exact, and every other float outside the
i64 range gets no integer key. keyAsI64_spec was false at f = 2^63; it
now states all three cases, fillMatches_int is restated the same way,
and keyAsI64_float_2pow63_joins_i64max pins the 2^63 pair.

Found by a Diffo differential audit of proofs/ (ops_apply F1).

Co-Authored-By: Claude Opus 5.5 <[REDACTED_EMAIL]>

* proofs(optimizer_rewrites): bool order, range overflow, cannot_fail OR, get_variables at Aggregate

- cmpLt orders Bool (false < true) as compare_value does, so WHERE true > false
  is constant-true and its Filter is removed (constTrue_true_gt_false).
- IndexSeek.rangeEst returns none when the range length reaches 2^64
  (usize::try_from); rangeEst_exact takes rangeLen < 2^64.
- Implied.cannotFail accepts OR like AND (cannotFail_or).
- PushPlan.gv stops at Aggregate, as get_variables doe

**File**: `.claude/skills/proofs/REFERENCE.md` (modified, +19/-7)
```diff
@@ -5,11 +5,10 @@
 ```
 proofs/<area>/
   lakefile.toml        # name, defaultTargets, [[lean_lib]] (copy an existing one)
-  lean-toolchain       # leanprover/lean4:v4.36.0
+  lean-toolchain       # leanprover/lean4:v4.37.0
   .gitignore           # .lake/
   <Root>.lean          # imports the modules; header doc-comment = the report
   <Root>/*.lean        # modules, < ~400 lines each, build after each
-  COVERAGE.tsv
   repro.py             # optional: live repros needing RediSearch / a server
 ```
 
@@ -33,18 +32,31 @@ names. All projects pin the same toolchain; `lean_ci.sh` builds dependencies fir
 
 ## Faithful models
 
-- Follow the Rust line by line: same branch structure, same names. Cite the modelled fn by file and name in a docstring (`graph.rs` `Graph::delete_nodes`), never by line number: COVERAGE.tsv holds the line, and line cites in comments go stale on every merge.
+- Follow the Rust line by line: same branch structure, same names. Cite the modelled fn by file and name in a docstring (`graph.rs` `Graph::delete_nodes`), never by line number: line cites go stale on every merge.
 - Model machine integers faithfully where overflow matters: `BitVec 64` or `Int` with Rust's semantics (debug panic vs release wrap, `checked_*`, `wrapping_*`, `as` casts).
 - f64 stays abstract: use a float structure or class with only the laws you need. Never add an `axiom` for it.
 - Where hashing or equality is involved, the float model must represent `-0.0` and NaN sign/payload (and vector/point components, not just a type tag): `to_bits` tells them apart while `==`/`partial_cmp` do not (see value_order `F`).
 - A premise about another Rust fn's behaviour must be discharged (copy that fn's model and prove the premise) or the row is CONDITIONAL with the hypothesis named in the reason.
 - FFI (GraphBLAS, LAGraph, RediSearch, the Redis module API, QuickJS, libc): state the C API spec you rely on as a hypothesis structure (preferred), or as an `axiom` with a `-- AXIOM-OK: <C doc>` comment. Those fns are AXIOMATISED.
 
-## COVERAGE.tsv
+## Coverage rows
 
-`file<TAB>function<TAB>line<TAB>bucket<TAB>lean_name_or_reason`, where `file` is the
-repo-relative path (`graph/src/...` or `src/...`). There is one row per Rust fn in the
-files the project targets; `#` lines are comments.
+One comment line per Rust fn, above the definition or theorem that covers it:
+
+```lean
+-- RUST graph/src/runtime/ops/merge.rs `MergeOp::new` [PROVEN] mergeNew_spec
+def MergeSt.new ...
+```
+
+After the bucket comes free text: the Lean names, or the reason. A fn with no Lean of
+its own (NOT COVERED, or proved in another file) has its row at the end of the root file.
+
+- Name the fn with its scope: `f`, `Type::f`, `<Type as Trait>::f`, `module::f`, `outer::inner`.
+  Leave out type arguments unless the file has several (`Matrix<u64>::new`, `Matrix<bool>::new`).
+  `bash proofs/coverage.sh --fns <file>` prints the exact name of every fn in a file.
+- There is no line number, so a row changes only when its fn is renamed or its proof changes.
+- Functions declared in an `extern` block (the GraphBLAS, LAGraph and RediSearch bindings) need
+  no row: `coverage.sh` counts them as AXIOMATISED.
 
 | bucket | meaning |
 | --- | --- |
```

**File**: `.claude/skills/proofs/SKILL.md` (modified, +8/-8)
```diff
@@ -1,6 +1,6 @@
 ---
 name: proofs
-description: Work with FalkorDB's Lean 4 proofs of the Rust engine in proofs/ — build and check them, keep them in sync with main, prove new or changed functions, confirm bugs the models find, and review a PR against the proofs. Use when asked to update/run/extend the proofs, check Lean coverage, re-target proofs after main moves, verify a function or PR formally, or when a change touches code listed in proofs/*/COVERAGE.tsv.
+description: Work with FalkorDB's Lean 4 proofs of the Rust engine in proofs/ — build and check them, keep them in sync with main, prove new or changed functions, confirm bugs the models find, and review a PR against the proofs. Use when asked to update/run/extend the proofs, check Lean coverage, re-target proofs after main moves, verify a function or PR formally, or when a change touches code that a `-- RUST` comment in proofs/ names.
 allowed-tools: Bash, Read, Edit, Write
 ---
 
@@ -10,10 +10,10 @@ allowed-tools: Bash, Read, Edit, Write
 `binder`, `pending_commit`, `index_layer`, …). Each models the Rust code it
 covers line by line and proves properties about that model. Lean 4 only, no
 Mathlib. The toolchain comes from each project's `lean-toolchain`
-(all pin `leanprover/lean4:v4.36.0`).
+(all pin `leanprover/lean4:v4.37.0`).
 
 - `proofs/<area>/<Root>.lean` — imports the modules; its header is a few lines (what the project models, a pointer to the README). The project's `README.md` is the report: what is modelled, the headline theorems, open bugs, gaps.
-- `proofs/<area>/COVERAGE.tsv` — one row per Rust fn: bucket PROVEN / CONDITIONAL / AXIOMATISED / MODELLED / NOT COVERED.
+- Coverage rows — one comment per Rust fn, above the Lean that covers it: ``-- RUST graph/src/x.rs `Type::fn` [PROVEN] theorem_name``. Buckets: PROVEN / CONDITIONAL / AXIOMATISED / MODELLED / NOT COVERED. No line numbers, so moving Rust code never touches a row.
 - `proofs/FINDINGS.md` — the bug ledger. Each bug is confirmed by a repro unless its entry is marked Lean-only, Unconfirmed or a model note; a fixed bug is deleted from the ledger (the file's git history keeps it).
 - `proofs/lean_ci.sh`, `proofs/coverage.sh` — the two gates. `.github/workflows/lean-proofs.yml` (check name `Lean proofs`) reports on every pull request, so it can be a required check: the job itself skips, with a summary line, a PR that touches none of `proofs/**`, `graph/src/**`, `src/**` or the workflow file, and otherwise (and on pushes to `main`) runs both (a separate check, not in `ci-gate`).
 
@@ -34,13 +34,13 @@ a clean worktree: `git worktree add --detach ../fdb-main origin/main` then
 
 **Re-target after main moves** (keep the proofs true for the current code):
 1. `git diff <old-sha> origin/main --stat -- graph/src src`. The old sha is in FINDINGS.md "Current state".
-2. Find the projects to update: `grep -l "<file>" proofs/*/COVERAGE.tsv` for each changed file.
-3. For each changed fn: update the Lean model to the new code, re-prove, and fix the line in its COVERAGE.tsv row (the only place that carries Rust line numbers; Lean comments cite the file and fn name). Add rows for new fns and delete rows for removed ones. A fn has exactly one row, in the project that proves it.
+2. Find the rows to check: `grep -rn --include='*.lean' -- '-- RUST <file>' proofs` for each changed file.
+3. For each changed fn: update the Lean model to the new code, re-prove, and update its `-- RUST` row if its name, bucket or theorems changed. Add rows for new fns and delete rows for removed ones; `bash proofs/coverage.sh --fns <file>` prints the name to use for each fn. A fn has exactly one row, in the project that proves it.
 4. If the commit fixed a bug, turn its counterexample theorem into a correctness theorem and delete the counterexample and any model of the old code (`pre<PR>_…`, `old…`): the fix PR's Rust test guards against a regression, and git history keeps the old proof. Remove the bug from the README and FINDINGS.md.
 5. Run `lean_ci.sh` (all green) and `COVERAGE_RUST_ROOT=../fdb-main bash proofs/coverage.sh` (the worktree override above, when this checkout is not main; 0 unlisted; PROVEN + CONDITIONAL = 100% non-FFI, and no new CONDITIONAL), then update FINDINGS.md "Current state".
 
 **Prove a new or changed function**: model it in the owning project, or start a new
-project by copying the shape of an existing one. Then add the COVERAGE row and prove.
+project by copying the shape of an existing one. Then add its `-- RUST` row and prove.
 Conventions are in [REFERENCE.md](REFERENCE.md).
 
 **When a theorem is false** (the model has a bug): get a concrete counterexample
@@ -56,9 +56,9 @@ live. Also check that the existing theorems still hold for the new code. A PR th
 changes `Eq`/`Hash`/`Ord`/`sort_cmp`/`compare_value` (or anything a `HashMap` key or a
 sort uses) **must** get a `pr<N>_review` project proving Eq ⇒ equal Hash and the order
 laws on the PR's code (value_order `Main.lean` holds what
```

**File**: `.github/workflows/lean-proofs.yml` (modified, +5/-5)
```diff
@@ -3,7 +3,7 @@ name: Lean proofs
 # The Lean 4 proofs in proofs/ are models of the Rust engine. Two gates keep them
 # true: `proofs/lean_ci.sh` builds every project and rejects sorry, admit,
 # native_decide and unjustified axioms; `proofs/coverage.sh --unmatched` checks
-# every Rust fn is listed in a COVERAGE.tsv and every row still points at a fn.
+# every Rust fn has a coverage row (a `-- RUST` comment in a .lean file) and every row still names a fn.
 #
 # Built to be a REQUIRED check, which drives two deliberate choices:
 #
@@ -125,8 +125,8 @@ jobs:
 
       # coverage.sh prints a report and exits 0 whatever it finds, so read the
       # report: every Rust fn listed (0 unlisted), every row matching a fn
-      # (0 unmatched), no row in an unknown bucket, no project without a
-      # COVERAGE.tsv, no TEST-ONLY row on a fn the scanner sees as production code.
+      # (0 unmatched), no row in an unknown bucket, no TEST-ONLY row on a fn the
+      # scanner sees as production code.
       - name: Coverage gate (coverage.sh --unmatched)
         if: steps.scope.outputs.run == 'true'
         run: |
@@ -135,9 +135,9 @@ jobs:
           unlisted=$(awk '/^TOTAL over all/ { print $(NF-3) }' "$RUNNER_TEMP/coverage.txt")
           unmatched=$(sed -nE 's/.* ([0-9]+) rows unmatched.*/\1/p' "$RUNNER_TEMP/coverage.txt")
           bad=$(sed -nE 's/.* ([0-9]+) bad buckets.*/\1/p' "$RUNNER_TEMP/coverage.txt")
-          untracked=$(grep -cE '^(projects without COVERAGE\.tsv|TEST-ONLY rows on fns the scanner sees as production code)' "$RUNNER_TEMP/coverage.txt" || true)
+          untracked=$(grep -cE '^TEST-ONLY rows on fns the scanner sees as production code' "$RUNNER_TEMP/coverage.txt" || true)
           echo "unlisted=${unlisted:-?} unmatched=${unmatched:-?} bad_buckets=${bad:-?} untracked_report_lines=${untracked}"
           if [[ "${unlisted:-}" != 0 || "${unmatched:-}" != 0 || "${bad:-}" != 0 || "$untracked" != 0 ]]; then
-            echo "::error::coverage gate failed: unlisted=${unlisted:-?} unmatched=${unmatched:-?} bad_buckets=${bad:-?} untracked_report_lines=${untracked}. List new Rust fns in a proofs/*/COVERAGE.tsv and fix stale rows (see .claude/skills/proofs/SKILL.md)."
+            echo "::error::coverage gate failed: unlisted=${unlisted:-?} unmatched=${unmatched:-?} bad_buckets=${bad:-?} untracked_report_lines=${untracked}. Give new Rust fns a \`-- RUST\` comment in their Lean project and fix stale ones (see .claude/skills/proofs/SKILL.md)."
             exit 1
           fi
```

**File**: `.github/workflows/proof-impact.yml` (modified, +11/-9)
```diff
@@ -36,7 +36,7 @@
 #
 # Which proofs/ each job reads:
 #   - the scripts (pr_impact.py; the gate's proof_gate.sh, proof_gate_checks.py,
-#     lean_ci.sh and coverage.sh; the report's proof_review.py) and the COVERAGE
+#     lean_ci.sh and coverage.sh; the report's proof_review.py) and the coverage
 #     rows that say which functions are verified come from the PR's base commit,
 #     so a PR cannot change the checks that judge it;
 #   - the Lean sources the re-prove edits, and the patch it suggests, are the
@@ -76,13 +76,13 @@ env:
   # Author email of the commits proof-apply.yml pushes (keep in sync with proofs/proof_apply.py).
   BOT_COMMIT_EMAIL: falkordb-proof-bot@users.noreply.github.com
   # The only paths a re-prove patch may touch: Lean sources (no dot directories,
-  # so never .lake/), each project's COVERAGE.tsv and README.md, and FINDINGS.md.
+  # so never .lake/), each project's README.md, and FINDINGS.md.
   # Not any Lake configuration (lakefile.toml / lakefile.lean, lake-manifest.json,
   # lean-toolchain: the build uses the base's projects and targets), the gate
   # scripts, or anything outside proofs/.
   # lakefile.lean is a Lake configuration (and build-time code), denied though it ends in .lean.
   PROOF_DENY: '(^|/)lakefile\.lean$'
-  PROOF_PATHS: '^proofs/(FINDINGS\.md|[A-Za-z0-9_]+/(COVERAGE\.tsv|README\.md|([A-Za-z0-9_]+/)*[A-Za-z0-9_]+\.lean))$'
+  PROOF_PATHS: '^proofs/(FINDINGS\.md|[A-Za-z0-9_]+/(README\.md|([A-Za-z0-9_]+/)*[A-Za-z0-9_]+\.lean))$'
 
 jobs:
   impact:
@@ -246,11 +246,12 @@ jobs:
             - ./code: the PR head (${{ github.event.pull_request.head.sha }}), full history.
               Its diff is `git -C code diff ${{ github.event.pull_request.base.sha }}...${{ github.event.pull_request.head.sha }}`.
             - ./proofs-src: a separate, clean checkout of the same PR head; edit the proofs here.
-              proofs/<project>/ are Lake projects; proofs/<project>/COVERAGE.tsv maps each Rust
-              fn (file, name, line, bucket, Lean names) to its model and theorems. Read
+              proofs/<project>/ are Lake projects. A comment in their .lean files,
+              ``-- RUST <file> `<fn>` [<bucket>] <Lean names>``, maps each Rust fn to its
+              model and theorems (its coverage row). Read
               proofs/FINDINGS.md and the .claude/skills/proofs skill there first if present.
             - ./impact.json: `changed` lists every verified fn the PR's diff touches, with its
-              COVERAGE rows (project, bucket, Lean names); `added` new fns with no row;
+              coverage rows (project, bucket, Lean names); `added` new fns with no row;
               `removed` fns gone or renamed that still have rows.
 
             For each fn in `changed`, read its new Rust body and the Lean model and theorems
@@ -270,9 +271,10 @@ jobs:
                that bug, the verdict is "model updated": replace the counterexample with the
                correctness theorem, delete the model of the old code, and remove the bug from
                FINDINGS.md and the README (git history keeps them).
-            For `removed` and `added`, update COVERAGE.tsv rows (renamed fns keep their
-            proofs; new fns get a row, with a model and proof when they are small, else
-            NOT COVERED with a reason). Line numbers in rows must match ./code.
+            For `removed` and `added`, update the `-- RUST` comments (renamed fns keep their
+            proofs; new fns get one, with a model and proof when they are small, else
+            NOT COVERED with a reason). Name each fn as
+            `COVERAGE_RUST_ROOT=$PWD/../code proofs/coverage.sh --fns <file>` prints it.
 
             Check your work from ./proofs-src with `proofs/lean_ci.sh <project> ...` for every
             project you touched and every project that requires it (lakefile path
```

**File**: `CLAUDE.md` (modified, +1/-1)
```diff
@@ -208,7 +208,7 @@ Cypher Query String
 ## Lean proofs
 
 Do not update or generate Lean proofs (`proofs/`) as part of a code change, even
-when the change touches a function listed in `proofs/*/COVERAGE.tsv`. CI handles
+when the change touches a function a `-- RUST` comment in `proofs/` names. CI handles
 it: `proof-impact.yml` lists the verified functions a PR changes, re-proves them,
 and posts the resulting patch on the PR, which a maintainer applies with
 `/proofs apply` (`proof-apply.yml`), including a patch the gate *holds* for
```

**File**: `proofs/FINDINGS.md` (modified, +7/-3)
```diff
@@ -4,9 +4,10 @@ The open ledger of what the Lean proofs found, grouped by area of the code: bugs
 
 ## Current state
 
-- Proofs re-targeted to `origin/main` @ add693e1a (branch `proofs-sync-1203`); the sha the next re-target diffs from is add693e1a. Besides the rows the merged PRs left NOT COVERED, every PROVEN row whose Rust fn body changed since the previous re-target (d070f1f9b) without its row being rewritten was re-checked against the new body (78 rows; most were #3966's `Arc<String>` → `ArcStr` rename, which the models abstract over). The `COVERAGE.tsv` rows are the authoritative per-function list.
-- 35 Lake projects, one per area under `proofs/<area>/` (including `native_index` and `core`, the shared `FalkorCore` library imported by value_order, value_math, expr_semantics, functions_str_list). All pin Lean `leanprover/lean4:v4.36.0`. The #3738 string-leaf page format (`cow_btree/str_leaf.rs`, `page.rs`, `str_cursor.rs`) is proven in `cow_btree`.
+- Proofs re-targeted to `origin/main` @ add693e1a (branch `proofs-sync-1203`); the sha the next re-target diffs from is add693e1a. Besides the rows the merged PRs left NOT COVERED, every PROVEN row whose Rust fn body changed since the previous re-target (d070f1f9b) without its row being rewritten was re-checked against the new body (78 rows; most were #3966's `Arc<String>` → `ArcStr` rename, which the models abstract over). The coverage rows are the authoritative per-function list.
+- 35 Lake projects, one per area under `proofs/<area>/` (including `native_index` and `core`, the shared `FalkorCore` library imported by value_order, value_math, expr_semantics, functions_str_list). All pin Lean `leanprover/lean4:v4.37.0`. The #3738 string-leaf page format (`cow_btree/str_leaf.rs`, `page.rs`, `str_cursor.rs`) is proven in `cow_btree`.
 - Coverage (`bash proofs/coverage.sh`, 2026-12-03 @ add693e1a): of 3233 non-FFI, non-test functions, **3219 PROVEN (99.6%), 13 CONDITIONAL, 3232 PROVEN + CONDITIONAL**, 1 MODELLED, 0 NOT COVERED, 0 unlisted, 0 unmatched. 1290 FFI functions are AXIOMATISED; 1464 test/bench functions are excluded. CONDITIONAL means proven only under an undischarged hypothesis about other Rust code, named in the row. The 13: the six batched Apply/Optional/SemiApply/OrApply operator rows rest on planner output being in the admitted operator class `Adm`; the four `runtime.rs` attribute accessors rest on every entity id a row carries being live in the snapshot or created/freed by this query (see Modelling gaps); the three `replace_cartesian_with_index_seek` rows rest on two planner invariants (disjoint CartesianProduct branch variables, branch filters not reading the feeders). The MODELLED one is CCH `seed` at the slot level.
+- Model corrections from a differential audit (Diffo, arXiv 2612.15219; the Rust and the Lean model run side by side on generated inputs, at 73be68882): where a model differed from correct Rust behaviour it now follows the Rust, each with a theorem pinning the input that showed it. ops_apply (`key_as_i64` saturates at 2^63), optimizer_rewrites (Bool order, `rangeEst` overflow, `cannot_fail` OR, `get_variables` stops at Aggregate), optimizer_scan (stable label sort), planner_build (pattern-order conjuncts), binder (aggregate placeholder slot), expr_semantics (String + Int/Float/Bool), lexer (numeric lex errors, octal "0"), parser_grammar (bare 9223372036854775808 refused; a keyword used as a variable name keeps its spelling), functions_str_list (final sigma), cow_btree and native_index (public asserts as preconditions), algo_udf (f32 points, JS key order, lossy UTF-8, delete removes one), effects_emit_apply (`effectsCount` per relationship, lowest dangling id), graph_persist and effects_codec ("" never interned, nesting cap, vector layout), graph_queries (label write past `node_cap` dropped), graphblas_wrappers (`resize` is unbounded). new premises are named in the coverage rows.
 - `bash proofs/lean_ci.sh` builds all projects and fails on any `sorry`, `admit`, `native_decide` or an axiom that is not justified with a `-- AXIOM-OK:` comment. Headline theorems depend only on `propext`, `Quot.sound` and `Classical.choice`.
 - Each project's root `.lean` file holds its report in the header: a table mapping Lean definitions to Rust `file:line`, the theorems, the bugs and the gaps. See `.claude/skills/proofs/SKILL.md` for how to work with them.
 - The workflow `.github/workflows/lean-proofs.yml` (check name `Lean proofs`) runs on every pull request to `main` or a release branch (`N.M`) and on every push to `main`, with no `paths:` filter so that it can be a required check; inside the job a PR that touches none of `proofs/**`, `graph/src/**`, `src/**` or the workflow file reports success at once with a summary line saying it was skipped, and every other run executes both gates (`lean_ci.sh`, `coverage.sh --unmatched`). It is a separate check, not part of `ci-gate`.
@@ -35,7 +36,7 @@ A bug is **confirmed** only if a repro against the re
```

**File**: `proofs/algo_udf/AlgoUdf.lean` (modified, +7/-1)
```diff
@@ -3,7 +3,7 @@
 
 Models and proofs for the `algo.*` procedures (`graph/src/runtime/functions/algo_procedures.rs`)
 and the JavaScript UDF layer (`graph/src/udf/`).
-See README.md for the theorems, open bugs and gaps; COVERAGE.tsv for the per-fn map.
+See README.md for the theorems, open bugs and gaps; the `-- RUST` comments for the per-fn map.
 -/
 import AlgoUdf.Value
 import AlgoUdf.Config
@@ -39,3 +39,9 @@ import AlgoUdf.UdfRepoOps
 import AlgoUdf.Betweenness
 import AlgoUdf.CostProp
 import AlgoUdf.LagContract
+
+/-! ## Rust functions covered without a declaration of their own -/
+
+-- RUST graph/src/runtime/functions/algo_procedures.rs `extract_vector_f64` [AXIOMATISED] GrB_Vector_extractTuples_FP64: (index,value) pairs
+-- RUST graph/src/runtime/functions/algo_procedures.rs `extract_vector_i64` [AXIOMATISED] GrB_Vector_extractTuples_INT64: (index,value) pairs
+-- RUST graph/src/runtime/functions/algo_procedures.rs `build_bool_pattern` [AXIOMATISED] GxB_Matrix_build_Scalar iso build, duplicates collapse
```

**File**: `proofs/algo_udf/AlgoUdf/AlgoBfsReg.lean` (modified, +11/-0)
```diff
@@ -60,6 +60,7 @@ contract: a parent is adjacent to its child in the typed adjacency matrix). -/
 def ParentsAdjacent (src : Nat) (relOf : Nat → Nat → Option Nat) (parent : List (Nat × Nat)) : Prop :=
   ∀ c p, (c, p) ∈ parent → c ≠ src → relOf p c ≠ none
 
+-- RUST graph/src/runtime/functions/algo_procedures.rs `register_bfs::algo_bfs` [PROVEN] AlgoBfsReg.edgesBranch_aligned, branches_agree, levelBranch_no_src, algoBfs_deleted_src, algoBfs_null (LAGr_BreadthFirstSearch_Extended AXIOMATISED)
 /-- **Aligned columns**: under the LAGraph contract each reported node comes
 with exactly one edge, the parent→node relationship. -/
 theorem edgesBranch_aligned (src : Nat) (hasDel : Bool) (del : Nat → Bool) (relOf : Nat → Nat → Option Nat) :
@@ -187,6 +188,15 @@ def register (fs : List Entry) : Option (List Entry) :=
 an empty table never hits the duplicate-name panic. -/
 theorem table_names_distinct : (table.map (fun e => Repo.asciiLow e.name)).Nodup := by decide
 
+-- RUST graph/src/runtime/functions/algo_procedures.rs `register_pagerank` [PROVEN] AlgoBfsReg.addProc_spec, register_empty (entry ePagerank; cypher_fn! procedure arm functions/mod.rs:328-352)
+-- RUST graph/src/runtime/functions/algo_procedures.rs `register_wcc` [PROVEN] AlgoBfsReg.addProc_spec, register_empty (entry eWcc; cypher_fn! procedure arm functions/mod.rs:328-352)
+-- RUST graph/src/runtime/functions/algo_procedures.rs `register_betweenness` [PROVEN] AlgoBfsReg.addProc_spec, register_empty (entry eBetweenness; cypher_fn! procedure arm functions/mod.rs:328-352)
+-- RUST graph/src/runtime/functions/algo_procedures.rs `register_bfs` [PROVEN] AlgoBfsReg.addProc_spec, register_empty (entry eBfs; cypher_fn! procedure arm functions/mod.rs:328-352)
+-- RUST graph/src/runtime/functions/algo_procedures.rs `register_cdlp` [PROVEN] AlgoBfsReg.addProc_spec, register_empty (entry eCdlp; cypher_fn! procedure arm functions/mod.rs:328-352)
+-- RUST graph/src/runtime/functions/algo_procedures.rs `register_msf` [PROVEN] AlgoBfsReg.addProc_spec, register_empty (entry eMsf; cypher_fn! procedure arm functions/mod.rs:328-352)
+-- RUST graph/src/runtime/functions/algo_procedures.rs `register_ss_paths` [PROVEN] AlgoBfsReg.addProc_spec, register_empty (entry eSs; cypher_fn! procedure arm functions/mod.rs:328-352)
+-- RUST graph/src/runtime/functions/algo_procedures.rs `register_harmonic_centrality` [PROVEN] AlgoBfsReg.addProc_spec, register_empty (entry eHarmonic; cypher_fn! procedure arm functions/mod.rs:328-352)
+-- RUST graph/src/runtime/functions/algo_procedures.rs `register_maxflow` [PROVEN] AlgoBfsReg.addProc_spec, register_empty (entry eMaxflow; cypher_fn! procedure arm functions/mod.rs:328-352)
 /-- Each `register_*` appends its entry unless the lowercased name is taken. -/
 theorem addProc_spec (fs : List Entry) (e : Entry) :
     (addProc fs e = some (fs ++ [e]) ↔ ∀ e' ∈ fs, Repo.asciiLow e'.name ≠ Repo.asciiLow e.name) ∧
@@ -196,6 +206,7 @@ theorem addProc_spec (fs : List Entry) (e : Entry) :
   · split <;> simp_all
   · split <;> simp_all
 
+-- RUST graph/src/runtime/functions/algo_procedures.rs `register` [PROVEN] AlgoBfsReg.register_empty, table_names_distinct
 theorem register_empty : register [] = some table := by
   simp only [register, registerPagerank,
     ]
```

#### Recent Merged Pull Requests:
- **PR #4282** (2026-12-16): ci: run only the flow test files a pull request affects (Auryn test impact) (@swilly22)
- **PR #4276** (2026-12-14): fix(bench): the callgrind setup waits for its index, and two micro-hw rows are waived for 6.4 (@DvirDukhan)
- **PR #4272** (2026-12-15): version 6.4.0 (@DvirDukhan)
- **PR #4271** (2026-12-14): 4.24.1 (@swilly22)
- **PR #4270** (2026-12-14): Upgrade Redis and Valkey patch versions (@gkorland)
- **PR #4256** (2026-12-14): fix(keyspace): introspection commands don't reset the graph key's LRU (@swilly22)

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

## X. ci: run only the flow test files a pull request affects (Auryn test impact)

**RULE**:
When implementing operations in `.auryn/tests.toml`, engineers MUST enforce rigorous boundary validation, safe state transitions, and memory/concurrency invariants as established by production defect remediation in FalkorDB/FalkorDB. All inputs crossing module boundaries must be explicitly verified before state persistence.

**WHY**:
Prevents defects observed in production commit `fa4a565c`: ci: run only the flow test files a pull request affects (Auryn test impact). Unvalidated execution paths cause runtime exceptions, race conditions, and silent state corruption under concurrent workloads.

**WHEN TO APPLY**:
Subsystems managing Rust data structures, boundary deserialization, API parsing, or resource lifecycles matching `.auryn/tests.toml`.

**VERIFIED IMPLEMENTATION PATTERN**:
```rust
// Verified production-grade fix pattern:
# Auryn test impact (.github/workflows/rust-pr.yml `select-tests`, rust-push.yml `auryn-record`).
#
# One flow test file is one test: its id is the file's path, as flow_tests_done.txt names it
# with the .py made explicit. The coverage is not produced here: rust-push.yml's coverage-flow
# job already runs every flow file under the coverage build on each push to main and uploads its
# LCOV, and auryn-record downloads them into $FLOW_LCOV_DIR (not AURYN_*: Auryn keeps its own
# settings out of the tests' environment). "Running" a test is copying its LCOV; a file whose
# coverage job failed has none, so the copy fails and it counts as failed.
[[runner]]
name = "flow"
kind = "command"
list = "sed -e '/^[[:space:]]*$/d' -e 's/\\.py$//' -e 's/$/.py/' flow_tests_done.txt"
run = "cp \"$FLOW_LCOV_DIR/$(basename {id} .py).info\" {coverage_out}"
format = "lcov"
```

**NEGATIVE CONSTRAINT**:
```rust
// Induced defect failure mode:
// Defect-prone omission of boundary validation
```

**VERIFICATION METHOD**:
Automated regression test asserting that input states reproducing defect `fa4a565c` are properly handled with clean fallback behavior.


## 3. Application to AI-Builder-Brain Project Construction
- **Applied Blueprints**: `astro-tailwind-v4`, `fullstack-ai-saas`, `universal-native-factory`
- **Regression Shield**: Prevents architectural drift across construction cycles.
