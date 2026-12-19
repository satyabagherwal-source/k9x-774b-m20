# Domain H — Technical Construction Intelligence: Technical Construction Intelligence: falkordb-falkordb-learnings Core Invariants

<!-- PROVENANCE_START
{
  "source_repository": "falkordb-falkordb-learnings",
  "source_url": "unknown",
  "source_version": "HEAD",
  "license": "Open-Source",
  "timestamp": "2026-12-19T20:01:39.112Z",
  "ai_provider": "universal-multi-artifact-distributor",
  "generator_version": "2.0.0-universal",
  "learning_id": "LEARN-EVO-falkordb-falkordb-learnings",
  "canonical_classification": "domain_intelligence"
}
PROVENANCE_END -->
> **Provenance**: Harvested from [falkordb-falkordb-learnings](unknown) (Revision: `HEAD`).  
> **License**: Open-Source | **Timestamp**: `2026-12-19T20:01:39.112Z`  
> **Learning ID**: `LEARN-EVO-falkordb-falkordb-learnings`


## 1. Domain Taxonomy & Context
- **Canonical Domain**: Domain H (Technical Construction Intelligence)
- **Secondary Corroborating Domains**: K (Quality & Verification Intelligence), G (Architecture Intelligence), M (Feedback & Evolution Intelligence), D (Research & Knowledge Intelligence), I (Content & Information Intelligence), J (Search & Distribution Intelligence), A (Human & Need Intelligence), F (Design Intelligence), L (Deployment & Operations Intelligence)
- **Confidence Rating**: 66%

## 2. Core Domain Invariants & Discovered Laws
The following architectural invariants have been empirically discovered and recorded from falkordb-falkordb-learnings:

> **Canonical Learning Artifact**: `07_PROJECT_LEARNING/falkordb-falkordb-learnings.md`  
> **Source**: github ([https://github.com/FalkorDB/FalkorDB](https://github.com/FalkorDB/FalkorDB))  
> **Source Version**: `a3d265a5`  
> **License**: NOASSERTION  
> **Synthesized By**: zero-clone-structural-synthesizer  
> **Timestamp**: 2026-12-19T20:00:45.103Z  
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
> **Harvest Timestamp**: 2026-12-19T20:00:45.098Z  
> **Compliance State**: Free Tier Guaranteed | Strict Rate-Limit Backoff Honored  

---

## 1. Context & Architectural Overview
- **Repository / Resource**: `FalkorDB/FalkorDB`
- **Description**: A super fast Graph Database uses GraphBLAS under the hood for its sparse adjacency matrix graph representation. Our goal is to provide the best Knowledge Graph for LLM (GraphRAG).
- **Primary Language / Ecosystem**: Rust
- **Discovered Manifests / Configurations**: Cargo.toml, README.md
- **Stars / Engagement**: 10600 stars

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

### Incident Patch 1: `a3d265a5` (2026-12-18)
**Commit Message**: fix: graph registry keyed by graph identity, not name (#2782) (#3424)

* fix: graph registry keyed by graph identity, not name (#2782)

GRAPH_REGISTRY was keyed by key name only, so the same name in two Redis
databases displaced the first graph: debug builds panicked, release builds
left the first graph rejecting every write. MOVE and SWAPDB hit the same
failure.

The registry is now keyed by the graph's own pointer and records each
graph's (db, name). RENAME and MOVE relocate the entry from the key's value,
SWAPDB swaps db fields. Multi-key RDB save/load, virtual keys, telemetry and
the constraint-settle replication now address the graph's own db.

Co-Authored-By: Claude Opus 5.5 <[REDACTED_EMAIL]>

* fix: SAVE slices belong to the graph their key holds; telemetry batches group by graph identity; MOVE deletes the source telemetry stream

Co-Authored-By: Claude Opus 5.5 <[REDACTED_EMAIL]>

* fix: MOVE deletes the source telemetry stream only for a graph; read the stream length before another query logs

Co-Authored-By: Claude Opus 5.5 <[REDACTED_EMAIL]>

* fix: MOVE deletes a graph's telemetry stream by the moved value, not by a lossy key name

move_from matched the moved key's los

**File**: `proofs/FINDINGS.md` (modified, +0/-2)
```diff
@@ -30,7 +30,6 @@ A bug is **confirmed** only if a repro against the real Rust shows it, and it is
 - **Config rewrite** (confirmed live on add693e1a; not filed): native configs accept values through the load-argument path or `GRAPH.CONFIG SET` that their native range rejects, so `CONFIG REWRITE` saves a line the next start refuses and the server aborts. Live on add693e1a (#3419, the `VKEY_MAX_ENTITY_COUNT` fix, is merged and does not change this): `loadmodule … CACHE_SIZE 2000` → `graph.CACHE_SIZE 2000` → restart "argument must be between 0 and 1000 inclusive … aborting"; `GRAPH.CONFIG SET JS_HEAP_SIZE 5000000000` → restart "between 0 and 4294967296 … aborting". Lean also shows `THREAD_COUNT` > 1024 and `NODE_CREATION_BUFFER` > 2^30 by load argument. C writes no `graph.*` lines on rewrite. Lean `ConfigRewrite.rewrite_reload_counterexamples`.
 - **Module-load and config arguments**: C's `strtoll` skips leading whitespace and Rust's integer parsing does not, so `--loadmodule … CACHE_SIZE " 10"` and `GRAPH.CONFIG SET RESULTSET_SIZE " 5"` succeed on C and are refused by Rust (`leading_space_divergence`, confirmed live on add693e1a: `CACHE_SIZE " 10"` aborts module load on Rust, C loads and reports 10). Rust accepts `INDEX_WORKER_THREADS`, `BOLT_PORT`, `EFFECTS_COMPRESSION`, which C refuses (`rust_only_names`, intended).
 - **Redis layer**: loose TIMEOUT/version/arity parsing; several output-format differences.
-- #2782 (srv): GRAPH_REGISTRY is keyed by name, not (db, name), so CREATE `shared` in db0, db1, db0 → the third write aborts with "deleted or replaced" (C ok ×3; live on add693e1a: Rust "graph was deleted or replaced while the query was running, aborting"). Lean bug2782_same_name_other_db_aborts; property KeyspaceRegistered. Fix pending in #3424 (open).
 - **`shutdown_within`** (latent; #3502 merged; `search_concurrency` `PoolWithin`, repro `proofs/search_concurrency/repro/threadpool_within.rs`): a `shutdown_within(50ms)` behind a concurrent blocking `shutdown()` waits on the `workers` mutex, which `shutdown` holds across `join` (`threadpool.rs:155-158`, `:175`), past its limit and forever if a job never returns (`within_blocks_behind_shutdown`, `holdEnd_ge`; live earlier: still blocked after 3 s; not re-run on add693e1a, code unchanged). It now has a production caller, `OnlineBuild::stop_within` (`index/falkordb/online_build.rs:236`), but that pool is only ever stopped through `shutdown_within`, so the two never race there: still latent.
 - #3226 (idx locks): a write that commits while its own index scan is open (scan below LIMIT) re-takes the RediSearch spec lock as a writer while holding it as a reader, and the server aborts at spec.c:2304; the same path takes the GIL while holding RediSearch's global lock (stall with RESTORE). It needs a Fulltext or Vector index (Range indexes are native since #3751): live on add693e1a, `CREATE FULLTEXT INDEX FOR (n:W) ON (n.s)` over 2000 nodes then `CALL db.idx.fulltext.queryNodes('W','hello') YIELD node WITH node LIMIT 10 SET node.s = node.s + ' x' RETURN count(node)` aborts the server ("attempted to upgrade a spec read lock to a write lock", spec.c:2304). The RESTORE stall and the BGSAVE pending-slots mutex (issue part 2) were not re-run. Lean SC.Locks.bug3226_open_scan_upgrade; property noReacquire. Fix pending in #3223 (open).
 - **W2-pending-2** (stats): entities created and deleted in the same segment vanish from the stats (cancel path `pending.rs:841-960`, `cancelled_nodes.insert` `:877`; counters in `commit`, `:1379`, `:1434-1458`, `:1463`). Confirmed live on add693e1a: `CREATE (a:L {v:1, w:2}) DELETE a` → Rust `Labels added: 1`, C `Labels added: 1, Nodes created: 1, Properties set: 2, Nodes deleted: 1`; `CREATE (a)-[r:R {v:1}]->(b) DELETE a, b` → Rust no counters, C `Nodes created: 2, Properties set: 1, Relationships created: 1, Nodes deleted: 2, Relationships deleted: 1`.
@@ -93,7 +92,6 @@ A bug is **confirmed** only if a repro against the real Rust shows it, and it is
 
 - **W2-effects-1**: a write that only registers a name ships no payload (`runtime/ops/commit.rs:107`, `pending.rs:1986` `effects_count`; Lean `gate_drops_schema_only`). Example: `OPTIONAL MATCH (n:Nope) SET n:L6`. The next payload is refused, which forces a full resync, and during AOF load the server exits. Confirmed live on add693e1a with a replica: after `OPTIONAL MATCH (n:Nope) SET n:L7`, `CREATE (:L7)` on the primary made the replica log "Diverged payload" and force a full resync (`sync_full` 1 → 2).
 - **W2-effects-4**: a refused buffer's CREATE_INDEX is not rolled back, because the Indexer is shared by `Arc` across versions (`effects/v3/apply.rs:477`, `index/indexer.rs:149-165`; code-checked on add693e1a, not re-run).
-- #2653 (store): a non-UTF-8 graph key is replicated and signalled through from_utf8_lossy (`\xc3(bin` → `\xef\xbf\xbd(bin`), so the replica writes a different key (live on add693e1a: primary key `\xc3(bin`, replica key `\xef\xbf\xbd(bin`). Lean bug2653_nonutf8_key_m
```

**File**: `proofs/graph_persist/GraphPersist/Persist.lean` (modified, +4/-0)
```diff
@@ -1,5 +1,6 @@
 import GraphPersist.Persist.RoundTrip
 import GraphPersist.Persist.MultiLoad3
+import GraphPersist.Persist.MultiDb
 import GraphPersist.Persist.Indexes
 import GraphPersist.Persist.IdBound
 /-!
@@ -33,6 +34,9 @@ schema, payload directory, then each payload. This file models the encoder
   holds more than `vkey_max` entities, key 0 holds every matrix.
 * `multi_load` (`MultiLoad3.lean`) — the multi-key decode accumulates the same pending graph whatever
   order Redis hands the keys over in, and that graph is the single-key one.
+* `multi_load_db`, `two_dbs_same_name` (`MultiDb.lean`) — `DECODE_STATE` keyed by
+  `(db, graph name)`: a graph finalizes at its own `(db, name)` whatever other graphs'
+  keys are interleaved, so one name in two databases no longer collides (#2782).
 * `rebuild_calls`, `rebuild_entity`, `rebuild_meta_first` (`Indexes.lean`) — one
   `create_index_sync` per (attribute, field) in `field_order`, language/stopwords carried
   by the first full-text field only.
```

**File**: `proofs/graph_persist/GraphPersist/Persist/KeyRT.lean` (modified, +1/-1)
```diff
@@ -164,7 +164,7 @@ theorem key_rt (C : Codecs M Tn Nm Ix Cn) (g : G M Tn Nm Ix Cn) (hw : WF C g) (K
 ENCODING_VERSION = 20` (serializers/mod.rs). -/
 def checkVer (encver : Int) : Bool := decide (19 ≤ encver) && decide (encver ≤ 20)
 
--- RUST src/serializers/decoder/mod.rs `rdb_load_graph` [PROVEN] Persist.rdbLoad (version gate checkVer) + rdbKey (+ stepKey for key_count > 1): key_rt, run_keys, run_prefix_pending, multi_load (any key order); key_count 1: key_rt K=1 + fold_build; key_rt_ver, rdbLoad_refuses; #3967 RelationMatrices tensors pass push_tensor (Persist.decTns; WF.tfit): decTns_rt0, decTn_refuses; #3643 check_header (2^34 id cap): IdBound.rdbKeyChecked: key_rt_ver_checked (within the cap); COUNTEREXAMPLE key_rt_ver_fails_past_id_bound
+-- RUST src/serializers/decoder/mod.rs `rdb_load_graph` [PROVEN] Persist.rdbLoad (version gate checkVer) + rdbKey (+ stepKey for key_count > 1): key_rt, run_keys, run_prefix_pending, multi_load (any key order); DECODE_STATE keyed by (db, graph name), meta_keys (db, key) (#3424): Persist.stepKeyDb/runKeysDb: runKeysDb_sep, multi_load_db, two_dbs_same_name; key_count 1: key_rt K=1 + fold_build; key_rt_ver, rdbLoad_refuses; #3967 RelationMatrices tensors pass push_tensor (Persist.decTns; WF.tfit): decTns_rt0, decTn_refuses; #3643 check_header (2^34 id cap): IdBound.rdbKeyChecked: key_rt_ver_checked (within the cap); COUNTEREXAMPLE key_rt_ver_fails_past_id_bound
 /-- `rdb_load_graph(rdb, encver, ..)` (:112): the gate, then `rdbKey`, before any read. -/
 def rdbLoad (C : Codecs M Tn Nm Ix Cn) (encver : Int) : Dec (Hdr Nm × Sch Nm Ix Cn × List (PR M Tn)) :=
   if checkVer encver then rdbKey C else Dec.fail
```

**File**: `proofs/graph_persist/GraphPersist/Persist/MultiDb.lean` (added, +205/-0)
```diff
@@ -0,0 +1,205 @@
+import GraphPersist.Persist.MultiLoad3
+/-! # `DECODE_STATE` across graphs and databases (decoder/mod.rs, #3424)
+
+`rdb_load_graph(rdb, db, encver, key_name, cache_size)`, `key_count > 1` branch, on the
+whole `DECODE_STATE` (serializers/mod.rs): `pending` and `finalized` are keyed by the
+`DbKey` `(db, hdr.graph_name)`, and a virtual key is recorded in `meta_keys` as
+`(db, key_name)`. `stepKeyDb` runs `Pending.stepKey` — the step of one graph's entry — on
+the entry `(db, hdr.graph_name)` and leaves every other entry alone.
+
+* `runKeysDb_sep` — an entry's fate depends only on the keys of that `(db, graph name)`:
+  the keys of other graphs, interleaved in any way, do not touch it.
+* `multi_load_db` — `multi_load` on the whole state: a graph of database `d`, its keys
+  loaded in any order, finalizes at `(d, name)`, and `meta_keys` gets its virtual keys,
+  each with `d`.
+* `two_dbs_same_name` — two graphs of one name in two databases, their keys interleaved in
+  any way, each finalize to themselves (#2782: keyed by name, their slices were folded into
+  one pending graph).
+-/
+namespace GraphPersist.Persist
+open GraphPersist
+
+variable {M Tn Nm Ix Cn : Type} [DecidableEq Nm]
+
+/-- `DECODE_STATE`'s `pending`, `finalized` and `meta_keys`. -/
+structure DSM (M Tn Nm Ix Cn : Type) where
+  pending : Int × Nm → Option (PG M Tn Nm Ix Cn)
+  finalized : Int × Nm → Option (Restore M Tn Nm Ix Cn)
+  metaKeys : List (Int × Nm)
+
+def DSM.empty : DSM M Tn Nm Ix Cn := ⟨fun _ => none, fun _ => none, []⟩
+
+/-- The entry `k`, as the one-graph state `stepKey` works on. -/
+def DSM.at (dsm : DSM M Tn Nm Ix Cn) (k : Int × Nm) : DS M Tn Nm Ix Cn := ⟨dsm.pending k, dsm.finalized k, []⟩
+
+/-- One key as `rdb_load_graph` sees it after its reads: its database (`io_db`), name, the
+header and schema it carries and its payloads. -/
+structure LKey (M Tn Nm Ix Cn : Type) where
+  db : Int
+  kn : Nm
+  hdr : Hdr Nm
+  sch : Sch Nm Ix Cn
+  prs : List (PR M Tn)
+
+/-- The `DbKey` of the graph a key belongs to: `(db, hdr.graph_name)`. -/
+def LKey.gk (it : LKey M Tn Nm Ix Cn) : Int × Nm := (it.db, it.hdr.name)
+
+/-- `rdb_load_graph`'s multi-key branch on the whole state; also returns `is_virtual`. -/
+def stepKeyDb (C : Codecs M Tn Nm Ix Cn) (dsm : DSM M Tn Nm Ix Cn) (it : LKey M Tn Nm Ix Cn) :
+    DSM M Tn Nm Ix Cn × Bool :=
+  let r := stepKey C (dsm.at it.gk) it.kn it.hdr it.sch it.prs
+  (⟨fun k => if k = it.gk then r.1.pending else dsm.pending k,
+    fun k => if k = it.gk then r.1.finalized else dsm.finalized k,
+    dsm.metaKeys ++ r.1.metaKeys.map (it.db, ·)⟩, r.2)
+
+def runKeysDb (C : Codecs M Tn Nm Ix Cn) : DSM M Tn Nm Ix Cn → List (LKey M Tn Nm Ix Cn) → DSM M Tn Nm Ix Cn
+  | dsm, [] => dsm
+  | dsm, it :: rest => runKeysDb C (stepKeyDb C dsm it).1 rest
+
+/-- Two states agree on entry `k`. -/
+def Agree (k : Int × Nm) (a b : DSM M Tn Nm Ix Cn) : Prop := a.pending k = b.pending k ∧ a.finalized k = b.finalized k
+
+theorem step_agree (C : Codecs M Tn Nm Ix Cn) (k : Int × Nm) (a b : DSM M Tn Nm Ix Cn) (it : LKey M Tn Nm Ix Cn)
+    (h : Agree k a b) : Agree k (stepKeyDb C a it).1 (stepKeyDb C b it).1 := by
+  by_cases hk : k = it.gk
+  · subst hk; simp [Agree, stepKeyDb, DSM.at, h.1, h.2]
+  · simp [Agree, stepKeyDb, hk, h.1, h.2]
+
+theorem step_other (C : Codecs M Tn Nm Ix Cn) (k : Int × Nm) (a : DSM M Tn Nm Ix Cn) (it : LKey M Tn Nm Ix Cn)
+    (hk : it.gk ≠ k) : Agree k (stepKeyDb C a it).1 a := by
+  simp [Agree, stepKeyDb, Ne.symm hk]
+
+theorem run_agree (C : Codecs M Tn Nm Ix Cn) (k : Int × Nm) :
+    ∀ (items : List (LKey M Tn Nm Ix Cn)) (a b : DSM M Tn Nm Ix Cn), Agree k a b →
+      Agree k (runKeysDb C a items) (runKeysDb C b items)
+  | [], _, _, h => h
+  | it :: rest, a, b, h => run_agree C k rest _ _ (step_agree C k a b it h)
+
+/-- **Separation.** Entry `k` after any sequence of keys is what the keys of graph `k`
+alone make of it. -/
+theorem runKeysDb_sep (C : Codecs M Tn Nm Ix Cn) (k : Int × Nm) :
+    ∀ (items : List (LKey M Tn Nm Ix Cn)) (dsm : DSM M Tn Nm Ix Cn),
+      Agree k (runKeysDb C dsm items) (runKeysDb C dsm (items.filter fun it => it.gk = k))
+  | [], _ => ⟨rfl, rfl⟩
+  | it :: rest, dsm => by
+    by_cases hk : it.gk = k
+    · simp only [runKeysDb, List.filter_cons, hk, decide_true, ite_true]
+      exact runKeysDb_sep C k rest _
+    · simp only [runKeysDb, List.filter_cons, hk, decide_false]
+      have h1 := runKeysDb_sep C k rest (stepKeyDb C dsm it).1
+      have h2 := run_agree C k (rest.filter fun it => it.gk = k) _ _ (step_other C k dsm it hk)
+      exact ⟨h1.1.trans h2.1, h1.2.trans h2.2⟩
+
+/-- `stepKey`'s entry does not depend on the meta keys recorded so far. -/
+theorem stepKey_meta (C : Codecs M Tn Nm Ix Cn) (ds : DS M Tn Nm Ix Cn) (kn : Nm) (h : Hdr Nm) (s : Sch Nm Ix Cn)
+    (prs : List (PR M Tn)) :
+    (stepKey C ds kn h s prs).1 =
+      ⟨(stepKey C ⟨ds.pending, ds.finalized, []⟩ kn h s prs).1.pending,
+       (stepKey C ⟨ds.pending, 
```

**File**: `proofs/graph_persist/GraphPersist/RedisType.lean` (modified, +5/-2)
```diff
@@ -1,9 +1,12 @@
 import GraphPersist.RedisType.AuxData
 import GraphPersist.RedisType.Uuid
+import GraphPersist.RedisType.Db
 import GraphPersist.RedisType.VKeys
+import GraphPersist.RedisType.Sweep
 import GraphPersist.RedisType.Load
 import GraphPersist.RedisType.WrongType
 /-! `src/redis_type.rs` — see the module headers: `AuxData` (aux fields, persistence
-events, fork hook, graphmeta stubs), `Uuid` (virtual-key names), `VKeys` (virtual keys on
-save, `graph_rdb_save`, the stale-key sweeps), `Load` (`graph_rdb_load`, placeholders,
+events, fork hook, graphmeta stubs), `Uuid` (virtual-key names), `Db` (`io_db`, `in_db`,
+`for_each_db`, `RestoreDb`), `VKeys` (virtual keys on save, `graph_rdb_save`,
+`save_key_slice`, keyed by `(db, name)`), `Sweep` (the stale-key sweeps), `Load` (`graph_rdb_load`, placeholders,
 `finalize_pending_graphs`), `WrongType` (`wrong_type_compat`). -/
```

**File**: `proofs/graph_persist/GraphPersist/RedisType/AuxData.lean` (modified, +14/-14)
```diff
@@ -6,12 +6,12 @@ Source: origin/main `5c7af54f2` (line numbers re-pinned there).
 | here | there |
 | --- | --- |
 | `It`, `loadU`, `loadBuf` | the RDB aux stream: `save_unsigned`/`save_string`, `load_unsigned`/`load_string_buffer` |
-| `auxSave`               | `graph_aux_save` (:272-290) |
-| `auxLoad`               | `graph_aux_load` (:293-334) |
-| `metaAuxLoad`           | `graphmeta_aux_load` (:981-991) |
-| `Sub`, `onPersistence`  | `on_persistence` (:384-413; strips telemetry at every start) |
-| `preFork`               | `pre_fork_prepare` (:360-370) |
-| `metaFree`              | `graphmeta_free` (:971-977); `graphmeta_rdb_save` is `VKeys.metaSave` |
+| `auxSave`               | `graph_aux_save` |
+| `auxLoad`               | `graph_aux_load` |
+| `metaAuxLoad`           | `graphmeta_aux_load` |
+| `Sub`, `onPersistence`  | `on_persistence` (strips telemetry at every start) |
+| `preFork`               | `pre_fork_prepare` |
+| `metaFree`              | `graphmeta_free`; `graphmeta_rdb_save` is `VKeys.metaSave` |
 
 Names and scripts are byte strings; `String::from_utf8_lossy` is the identity on the UTF-8
 the module itself writes (a Rust `String`), so it is not modelled further.
@@ -41,18 +41,18 @@ inductive When where
   | after
   deriving DecidableEq, Repr
 
-/-- `strip_trailing_nul` (:266): one trailing NUL. -/
+/-- `strip_trailing_nul`: one trailing NUL. -/
 def strip (b : List UInt8) : List UInt8 := stripNul b
 
 -- RUST src/redis_type.rs `graph_aux_save` [PROVEN] RedisType.auxSave: aux_roundtrip, aux_after
-/-- `graph_aux_save` (:272): before the keys, the UDF libraries as `count, (name, code)*`,
+/-- `graph_aux_save`: before the keys, the UDF libraries as `count, (name, code)*`,
 each NUL-terminated (`save_string_nul`, :248); after the keys, a `0` placeholder. -/
 def auxSave (w : When) (libs : List (List UInt8 × List UInt8)) : List It :=
   match w with
   | .before => .u libs.length :: libs.flatMap fun (n, c) => [.buf (nulTerm n), .buf (nulTerm c)]
   | .after => [.u 0]
 
-/-- The library loop of `graph_aux_load` (:302-314). -/
+/-- The library loop of `graph_aux_load`. -/
 def readLibs : Nat → List It → Option (List (List UInt8 × List UInt8) × List It)
   | 0, r => some ([], r)
   | k + 1, r =>
@@ -76,7 +76,7 @@ structure AuxOut (Lib : Type) where
   rest : List It
 
 -- RUST src/redis_type.rs `graph_aux_load` [PROVEN] RedisType.auxLoad: aux_roundtrip, aux_after, aux_truncated, strip_keeps_inner_nul (UdfRepo::deserialize/register_udf are inputs)
-/-- `graph_aux_load` (:293). -/
+/-- `graph_aux_load`. -/
 def auxLoad {Lib : Type} (deser : List (List UInt8 × List UInt8) → Option (List Lib)) (w : When) (s : List It) :
     AuxOut Lib :=
   match w with
@@ -127,7 +127,7 @@ theorem aux_truncated {Lib : Type} (deser : List (List UInt8 × List UInt8) →
   simp [auxLoad, loadU, readLibs, loadBuf]
 
 -- RUST src/redis_type.rs `graphmeta_aux_load` [PROVEN] RedisType.metaAuxLoad: metaAuxLoad_spec
-/-- `graphmeta_aux_load` (:903): one placeholder read, finalize after the keys, always 0. -/
+/-- `graphmeta_aux_load`: one placeholder read, finalize after the keys, always 0. -/
 def metaAuxLoad (w : When) (s : List It) : Nat × Bool × List It :=
   (0, w == .after, ((loadU s).map Prod.snd).getD s)
 
@@ -157,7 +157,7 @@ inductive Act where
   deriving DecidableEq, Repr
 
 -- RUST src/redis_type.rs `on_persistence` [PROVEN] RedisType.onPersistence: onPersistence_spec, onPersistence_strip, onPersistence_sync_order (#3844 strip_telemetry_streams at every start)
-/-- `on_persistence` (:384): the actions it takes, in order. -/
+/-- `on_persistence`: the actions it takes, in order. -/
 def onPersistence : Sub → List Act
   | .syncRdbStart => [.createVKeys, .stripTelemetry]
   | .rdbStart | .aofStart | .syncAofStart => [.stripTelemetry]
@@ -183,7 +183,7 @@ theorem onPersistence_strip (s : Sub) :
 theorem onPersistence_sync_order : onPersistence .syncRdbStart = [.createVKeys, .stripTelemetry] := rfl
 
 -- RUST src/redis_type.rs `pre_fork_prepare` [PROVEN] RedisType.preFork: preFork_spec (wait_all = GraphBLAS effect)
-/-- `pre_fork_prepare` (:360): only on the main thread, wait on every registered graph. -/
+/-- `pre_fork_prepare`: only on the main thread, wait on every registered graph. -/
 def preFork {Gr : Type} (isMain : Bool) (registry : List Gr) : List Gr :=
   if isMain then registry else []
 
@@ -192,7 +192,7 @@ theorem preFork_spec {Gr : Type} (isMain : Bool) (registry : List Gr) :
   cases isMain <;> simp [preFork]
 
 -- RUST src/redis_type.rs `graphmeta_free` [PROVEN] RedisType.metaFree: metaFree_spec
-/-- `graphmeta_free` (:893): frees the dummy byte iff the pointer is non-null; returns the
+/-- `graphmeta_free`: frees the dummy byte iff the pointer is non-null; returns the
 number of frees. -/
 def metaFree (p : Option Unit) : Nat := if p.isSome then 1 else 0
 
```

**File**: `proofs/graph_persist/GraphPersist/RedisType/Db.lean` (added, +114/-0)
```diff
@@ -0,0 +1,114 @@
+/-! # Logical databases (redis_type.rs, #3424)
+
+| here | there |
+| --- | --- |
+| `ioDb`        | `io_db`: `RedisModule_GetDbIdFromIO` (FFI); its result is the `db` input of the load and save models |
+| `selectDb`    | `RedisModule_SelectDb(ctx, d)` (FFI): `ok d` = it returns `REDISMODULE_OK`; on failure the selection is unchanged |
+| `restoreDrop` | `RestoreDb::drop` (`graph_core.rs` since #3424): select the database saved when the guard was made |
+| `inDb`        | `in_db`: save the selected db, select `db`, run `f`, restore; `None` when `db` does not exist |
+| `forEachLoop`, `forEachDb` | `for_each_db`: select db `0, 1, …` until `SelectDb` fails, running `f` in each one `RedisModule_DbSize` reports non-empty, then restore |
+
+The context's selected database is the state `sel`; a callback `f` is a function of the
+database selected when it runs (that is the only part of the context it reads).
+`for_each_db`'s `while` loop is modelled with fuel: Redis has finitely many databases
+(`databases` in redis.conf), and `forEachDb_spec` holds for any fuel at least that number.
+The db counter is an `i32` starting at 0; it stays below that number, far from overflow.
+
+* `inDb_spec` — `in_db` runs `f` in `db` iff `db` exists, and the selection is restored.
+* `forEachDb_spec` — `for_each_db` runs `f` exactly in the non-empty databases `0..N`, in
+  order, and the selection is restored.
+-/
+namespace GraphPersist.RedisType
+
+-- RUST src/redis_type.rs `io_db` [AXIOMATISED] RedisModule_GetDbIdFromIO (FFI): RedisType.ioDb/ioDb_spec (the db is an input)
+/-- `io_db`: the database of the key an RDB callback runs for (`RedisModule_GetDbIdFromIO`,
+FFI; its answer is the input). -/
+def ioDb (dbOfIO : Int) : Int := dbOfIO
+
+theorem ioDb_spec (d : Int) : ioDb d = d := rfl
+
+/-- `RedisModule_SelectDb(ctx, d)`: the new selection and whether it returned `REDISMODULE_OK`. -/
+def selectDb (ok : Int → Bool) (sel d : Int) : Int × Bool :=
+  if ok d then (d, true) else (sel, false)
+
+-- RUST src/graph_core.rs `RestoreDb::of` [PROVEN] RedisType.inDb/forEachDb (`saved := sel`, RedisModule_GetSelectedDb = FFI): inDb_spec, forEachDb_spec
+-- RUST src/graph_core.rs `<RestoreDb as Drop>::drop` [PROVEN] RedisType.restoreDrop (graph_core::select_db of the saved db): restoreDrop_spec, inDb_spec, forEachDb_spec (SelectDb = FFI input)
+/-- `RestoreDb::drop`: `RedisModule_SelectDb(self.ctx, self.db)`. -/
+def restoreDrop (ok : Int → Bool) (sel saved : Int) : Int := (selectDb ok sel saved).1
+
+/-- The guard restores the database it saved whenever that database exists — always, as it
+was the selected one when the guard was made. -/
+theorem restoreDrop_spec (ok : Int → Bool) (sel saved : Int) (h : ok saved = true) :
+    restoreDrop ok sel saved = saved := by simp [restoreDrop, selectDb, h]
+
+-- RUST src/redis_type.rs `in_db` [PROVEN] RedisType.inDb: inDb_spec (f runs with db selected, original db restored; None when SelectDb fails), inDb_fst
+/-- `in_db(ctx, db, f)`: returns `f`'s result (or `None`) and the selection afterwards. -/
+def inDb {R : Type} (ok : Int → Bool) (sel db : Int) (f : Int → R) : Option R × Int :=
+  let saved := sel                       -- `RedisModule_GetSelectedDb`
+  let (sel1, r) := selectDb ok sel db
+  if r then (some (f sel1), restoreDrop ok sel1 saved)
+  else (none, restoreDrop ok sel1 saved)
+
+theorem inDb_fst {R : Type} (ok : Int → Bool) (sel db : Int) (f : Int → R) :
+    (inDb ok sel db f).1 = if ok db then some (f db) else none := by
+  by_cases h : ok db <;> simp [inDb, selectDb, h]
+
+/-- **`in_db` runs `f` with `db` selected iff `db` exists, and leaves the selection as it
+found it.** -/
+theorem inDb_spec {R : Type} (ok : Int → Bool) (sel db : Int) (f : Int → R) (hsel : ok sel = true) :
+    inDb ok sel db f = (if ok db then some (f db) else none, sel) := by
+  by_cases h : ok db <;> simp [inDb, selectDb, restoreDrop, h, hsel]
+
+/-- `for_each_db`'s loop from db `d`, `cur` selected: the outputs of `f` in order, and the
+selection at the end. -/
+def forEachLoop {β : Type} (ok nonEmpty : Int → Bool) (f : Int → List β) :
+    Nat → Nat → Int → List β × Int
+  | 0, _, cur => ([], cur)
+  | fuel + 1, d, cur =>
+    let (c1, r) := selectDb ok cur d
+    if r then
+      let (l, c2) := forEachLoop ok nonEmpty f fuel (d + 1) c1
+      ((if nonEmpty d then f d else []) ++ l, c2)
+    else ([], c1)
+
+-- RUST src/redis_type.rs `for_each_db` [PROVEN] RedisType.forEachDb/forEachLoop: forEachDb_spec, forEachLoop_spec (f on every non-empty db 0..N-1, N = first failing SelectDb; original db restored; SelectDb/DbSize = FFI inputs)
+/-- `for_each_db(ctx, f)`. -/
+def forEachDb {β : Type} (ok nonEmpty : Int → Bool) (f : Int → List β) (fuel : Nat) (sel : Int) :
+    List β × Int :=
+  let saved := sel
+  let (l, c) := forEachLoop ok nonEmpty f fuel 0 sel
+  (l, restoreDrop ok c saved)
+
+theorem forEachLoop_spec {β : Type} (ok nonEmpty : Int → Bool) (f : Int → List β) (N : Nat)
+    (h
```

**File**: `proofs/graph_persist/GraphPersist/RedisType/Load.lean` (modified, +113/-58)
```diff
@@ -1,43 +1,65 @@
+import GraphPersist.RedisType.Db
 /-! # Loading keys into the keyspace (redis_type.rs)
 
 | here | there |
 | --- | --- |
-| `ioKeyName`           | `io_key_name` (:84-95): NULL name → `""`, else the lossy UTF-8 rendering |
-| `MS`, `alloc`         | `GRAPH_REGISTRY`, `DECODE_STATE.placeholders`, and the `Arc<RwLock<ThreadedGraph>>` values (`some none` = a placeholder `ThreadedGraph`, `some (some v)` = a loaded graph) |
-| `loadWhole`           | `graph_rdb_load`, `LoadedKey::Graph` arm (:105-115) |
-| `loadPartial`         | `graph_rdb_load`, `LoadedKey::Partial` arm (:116-169) |
-| `finalizePending`     | `finalize_pending_graphs` (:729-761) + `install_graph` (:764-787) |
-| `metaLoad`            | `graphmeta_rdb_load` (:858-874) |
-| `ioCacheSize`, `cacheOnLoad` | `io_cache_size` (:69), which every RDB load passes to `rdb_load_graph` |
+| `ioKeyName`           | `io_key_name`: NULL name → `b""`, else the key's exact bytes (a `KeyName`, #3424) |
+| `MS`, `alloc`, `registerAt` | `GRAPH_REGISTRY` (`reg a` = where graph `a` lives, by its `graph_id`; `register_graph_at` = `registerAt`: the graph previously at that `(db, exact key)` is displaced, #3424), `DECODE_STATE.placeholders`, and the `Arc<RwLock<ThreadedGraph>>` values (`some none` = a placeholder `ThreadedGraph`, `some (some v)` = a loaded graph) |
+| `loadWhole`           | `graph_rdb_load`, `LoadedKey::Graph` arm: `register_graph_at(db, key_name, arc)` |
+| `loadPartial`         | `graph_rdb_load`, `LoadedKey::Partial` arm |
+| `finalizePending`     | `finalize_pending_graphs` + `install_graph` |
+| `metaLoad`            | `graphmeta_rdb_load` |
+| `ioCacheSize`, `cacheOnLoad` | `io_cache_size`, which every RDB load passes to `rdb_load_graph` |
 
-`fin` is `DECODE_STATE.finalized[graph_name]` as the decoder (`Persist.Pending`) leaves it:
-`none` after every key but the last of a multi-key graph, the finished graph after the last.
+A key `Nm` here is a `DbKey` (serializers/mod.rs): the database `io_db` reports (`Db.ioDb`)
+and the key's name. `placeholders`, `finalized` and `pending` are keyed by it (#3424), and
+`register_graph_at` records it as the graph's location; a graph's virtual keys are in its
+own database, so all keys of one graph share the database.
+
+`fin` is `DECODE_STATE.finalized[(db, graph_name)]` as the decoder (`Persist.Pending`) leaves
+it: `none` after every key but the last of a multi-key graph, the finished graph after the last.
 
 * `load_main_last` / `load_main_first` — whichever position the graph's own key has in
-  the load order, after `finalize_pending_graphs` the registry entry for the graph and the
-  value Redis holds under its key are the **same** `Arc`, holding the finished graph; no
-  virtual key is registered; all placeholders are dropped.
+  the load order, after `finalize_pending_graphs` exactly one registry entry is at the
+  graph's key, and it is the `Arc` Redis holds under that key, holding the finished graph;
+  no virtual key is registered; all placeholders are dropped.
+* `load_same_name_two_dbs` — two graphs of one name in two databases are both registered,
+  each at its own location (#2782: the name-keyed registry kept only the last).
+* `load_same_key_displaces` — loading a graph at a key another graph is registered at (a
+  second load into a key, `DEBUG RELOAD` after a non-flushing load) leaves only the new one.
 * `cache_size_on_load` — a loaded graph's query cache has the configured `CACHE_SIZE`.
 -/
 namespace GraphPersist.RedisType
 
 variable {Nm V : Type} [DecidableEq Nm]
 
--- RUST src/redis_type.rs `io_key_name` [PROVEN] RedisType.ioKeyName: ioKeyName_spec (GetKeyNameFromIO/StringPtrLen results are inputs)
-/-- `io_key_name`: `RedisModule_GetKeyNameFromIO` may return NULL. `lossy` is
-`String::from_utf8_lossy`. -/
-def ioKeyName (lossy : List UInt8 → String) (raw : Option (List UInt8)) : String :=
+-- RUST src/redis_type.rs `io_key_name` [PROVEN] RedisType.ioKeyName (#3424: exact bytes, KeyName::new(..).as_bytes() = the bytes, RedisLayer KeyName.asBytes_new): ioKeyName_spec (GetKeyNameFromIO/StringPtrLen results are inputs)
+/-- `io_key_name`: `RedisModule_GetKeyNameFromIO` may return NULL (then `b""`); else the
+key's bytes, exactly (a `KeyName`, compared by its bytes — no lossy step). -/
+def ioKeyName (raw : Option (List UInt8)) : List UInt8 :=
   match raw with
-  | none => ""
-  | some b => lossy b
+  | none => []
+  | some b => b
+
+theorem ioKeyName_spec : ioKeyName none = [] ∧ ∀ b, ioKeyName (some b) = b := ⟨rfl, fun _ => rfl⟩
 
-theorem ioKeyName_spec (lossy : List UInt8 → String) :
-    ioKeyName lossy none = "" ∧ ∀ b, ioKeyName lossy (some b) = lossy b := ⟨rfl, fun _ => rfl⟩
+/-- Two keys whose bytes differ are two names, whatever their UTF-8 rendering. -/
+theorem ioKeyName_inj (a b : List UInt8) (h : ioKeyName (some a) = ioKeyName (some b)) : a = b := h
 
 def fupd {α β : Type} [DecidableEq α] (f : α → β) (a : α) (x : β) : α → β := fun b => if b = a then x els
```

#### Recent Merged Pull Requests:
- **PR #4299** (closed): test: an Enterprise backend for the flow tests, and the nightly that runs it (@DvirDukhan)
- **PR #4282** (2026-12-16): ci: run only the flow test files a pull request affects (Auryn test impact) (@swilly22)
- **PR #4280** (2026-12-17): fix(vector): descriptive errors for db.idx.vector.query* procedures (@swilly22)
- **PR #4276** (2026-12-14): fix(bench): the callgrind setup waits for its index, and two micro-hw rows are waived for 6.4 (@DvirDukhan)
- **PR #4272** (2026-12-15): version 6.4.0 (@DvirDukhan)
- **PR #4271** (2026-12-14): 4.24.1 (@swilly22)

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
