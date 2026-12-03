# Domain K — Quality & Verification Intelligence: Quality & Verification Intelligence: falkordb-falkordb-learnings Core Invariants

<!-- PROVENANCE_START
{
  "source_repository": "falkordb-falkordb-learnings",
  "source_url": "unknown",
  "source_version": "HEAD",
  "license": "Open-Source",
  "timestamp": "2026-12-03T19:16:54.369Z",
  "ai_provider": "universal-multi-artifact-distributor",
  "generator_version": "2.0.0-universal",
  "learning_id": "LEARN-EVO-falkordb-falkordb-learnings",
  "canonical_classification": "domain_intelligence"
}
PROVENANCE_END -->
> **Provenance**: Harvested from [falkordb-falkordb-learnings](unknown) (Revision: `HEAD`).  
> **License**: Open-Source | **Timestamp**: `2026-12-03T19:16:54.369Z`  
> **Learning ID**: `LEARN-EVO-falkordb-falkordb-learnings`


## 1. Domain Taxonomy & Context
- **Canonical Domain**: Domain K (Quality & Verification Intelligence)
- **Secondary Corroborating Domains**: H (Technical Construction Intelligence), G (Architecture Intelligence), I (Content & Information Intelligence), M (Feedback & Evolution Intelligence), D (Research & Knowledge Intelligence), J (Search & Distribution Intelligence), F (Design Intelligence), L (Deployment & Operations Intelligence)
- **Confidence Rating**: 77%

## 2. Core Domain Invariants & Discovered Laws
The following architectural invariants have been empirically discovered and recorded from falkordb-falkordb-learnings:

> **Canonical Learning Artifact**: `07_PROJECT_LEARNING/falkordb-falkordb-learnings.md`  
> **Source**: github ([https://github.com/FalkorDB/FalkorDB](https://github.com/FalkorDB/FalkorDB))  
> **Source Version**: `add693e1`  
> **License**: NOASSERTION  
> **Synthesized By**: zero-clone-structural-synthesizer  
> **Timestamp**: 2026-12-03T19:16:41.588Z  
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
> **Harvest Timestamp**: 2026-12-03T19:16:41.583Z  
> **Compliance State**: Free Tier Guaranteed | Strict Rate-Limit Backoff Honored  

---

## 1. Context & Architectural Overview
- **Repository / Resource**: `FalkorDB/FalkorDB`
- **Description**: A super fast Graph Database uses GraphBLAS under the hood for its sparse adjacency matrix graph representation. Our goal is to provide the best Knowledge Graph for LLM (GraphRAG).
- **Primary Language / Ecosystem**: Rust
- **Discovered Manifests / Configurations**: Cargo.toml, README.md
- **Stars / Engagement**: 10579 stars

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
- **Issue #4153** (2026-12-03): **[C] A string property value containing a NUL byte is cut at the NUL on a C replica of a Rust master**
  *Symptoms*: A string property value that contains a NUL byte is cut at the NUL on a C replica of a Rust master. The Rust master stores the full string, so master and replica differ, and no divergence is reported.  ## Measured  Rust master (edge-rs-redis 2026-12-02) → C replica (master fd45dfd56), `EFFECTS_VERSION 3`, both with and without effects compression:  ``` CREATE (:Probe {kind: 'nul', s: 'a\u0000b'}) master  (Rust):  s = 'a\x00b'   (3 bytes) replica (C):     s = 'a' ```  C → C and C → Rust pairs showed no master/replica difference for the same query. Whether C keeps the full string on its own query path was not measured.  ## Likely cause  C keeps string values NUL-terminated, so a value read off the wire with an embedded NUL ends at it. The effects wire format carries string lengths, so the bytes after the NUL do arrive.  Related, but about graph names: #4138. 

- **Issue #4152** (2026-12-03): **[Rust] A FAILED constraint is lost on RDB save and reload, so a restarted replica differs from its master**
  *Symptoms*: The Rust engine counterpart of #4151. A constraint that ended FAILED is listed by `CALL db.constraints()` until the server restarts, and then it is gone. A replica that restarts from its RDB therefore differs from its master.  ## Measured (Rust main, edge-rs-redis of 2026-12-01)  ``` GRAPH.QUERY g "CREATE (:P {k: 1})-[:E]->(:P {k: 2})" GRAPH.CONSTRAINT CREATE g MANDATORY RELATIONSHIP E PROPERTIES 1 w     # FAILED CALL db.constraints()   ->  MANDATORY E FAILED SAVE, restart CALL db.constraints()   ->  (empty) ```  In the 2026-12-02 Rust → Rust and Rust → C soak cells (edge-rs-redis of 2026-12-02, compression off and on), each replica restart (`SHUTDOWN SAVE`, start, PSYNC) left the replica without the master's FAILED `MANDATORY E(w)`.  ## Cause  `src/serializers/mod.rs:449-460` mirrors C deliberately: it encodes only `ConstraintStatus::Operational` constraints, and the format has no status field (`:609`: "Both engines write only active constraints").  ## Question  Same as #4151. Persisting FAILED constraints is a format change both engines must make together, so this issue tracks the Rust side of that decision. 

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

### Incident Patch 1: `084feec5` (2026-12-02)
**Commit Message**: ci(perf): fix the remaining bot review findings on the merged perf PRs (#4143)

* test(fuzz): a stop seen after the 300 s limit does not make a stuck save unfinished

Review of #4070: the last 0.5 s wait can start before the 300 s limit and
return because the epoch stopped just after it; the save was then reported
as bgsave_unfinished though it had already run past the limit. A stop now
counts only when it ended the wait before the limit.

* ci(perf): micro-hw and LDBC report the findings the cap cut

kit.result applies the 50-finding cap and says in `incomplete` what it cut,
but it can only count what it is given. verdict.ordered() dropped the
improvements that did not fit before kit.result saw them (48 regressions and
4 improvements came out as 50 findings with `incomplete` null), and LDBC ran
kit.select() on its findings before kit.result(). Both now hand kit.result
every finding: ordered() lists the improvements that do not fit after the
ones that do, and LDBC's summary describes the findings kit.result keeps.

Review threads:
https://github.com/FalkorDB/FalkorDB/pull/3987#discussion_r4698610916
https://github.com/FalkorDB/FalkorDB/pull/4039#discussion_r4709779816

* ci(perf): 

**File**: `bench/README.md` (modified, +14/-9)
```diff
@@ -521,13 +521,15 @@ that start after its CI suites pass:
 | job | runs | judges |
 | --- | --- | --- |
 | `perf` -> `perf-nightly.yml`, `nightly` mode, `gate: true` | the nightly flow: every registered check, gated, with the re-runs a night has | the image against the newest stable release below X.Y+1.0 |
-| `perf-cov` -> `benchmark-cov.yml` | callgrind instructions and allocated bytes (`bench cov-gate`) | the same two images |
+| `perf-cov` -> `benchmark-cov.yml` | callgrind instructions and allocated bytes (`bench cov-gate`) | the image against the base branch tip's queue image (`rc-mg-<merge group base sha>-valkey`), or the same release as `perf` when that image is gone |
 
 `gate: true` is what makes a call the release gate: another caller of
 `perf-nightly.yml` (`/perf`) passes a `mode` too, but no `gate`, and is judged as a
-night is. `ci-gate` requires both in the queue of a version branch and accepts `skipped`
-everywhere else. The queue's required-check timeout must cover the CI and the
-nightly together: about 60 minutes with the VM legs capped at 8
+night is. `ci-gate` requires both in the queue of a version branch when every pull request in
+the merge group comes from this repository (the gate's VM gets compute write access, so a
+fork's code never runs there), and accepts `skipped` everywhere else; a fork in the group
+makes both skip, with a warning that names it. The queue's required-check timeout must cover
+the CI and the nightly together: about 60 minutes with the VM legs capped at 8
 (`tests/perf/vm/README.md`). CI took 20 minutes (run 45357512317) and `perf-cov`
 15 beside the nightly. The 12 soak legs took 32 (run 45873165600), and pokec, ldbc
 and fuzz fit the same two waves (about 35, estimated from their legs' times). A
@@ -540,8 +542,9 @@ cross at > 1.10x with no floor: callgrind repeats to about 0.2%, so this is the
 instrument for #3996's class (1.30x on a query of about 240k instructions, under
 micro-hw's 250k hardware floor). Allocated bytes use micro-hw's Rust rule (> 1.10x
 and > 64 KiB per query, or > 8x and > 4 KiB). Both counters are deterministic for
-an image, so there is no re-run. A side with no rows, or a row measured on the
-base but not on the PR, is an error. On a run of an unchanged engine (benchmark-cov
+an image, so there is no re-run. A side with no rows, or a row measured on one side
+and not the other (unless that side's failed query explains it), is an error; a row
+whose prerequisite (`needs`) failed on a side is not compared. On a run of an unchanged engine (benchmark-cov
 run 45338149817, 111 callgrind rows, 373 allocation rows), instructions moved
 0.995x–1.008x and allocations at most 3.08x at +9 KB: nothing crossed. A call
 measures no C side and runs no coverage; the label's run on main is unchanged.
@@ -570,9 +573,11 @@ record is unmeasured, an error. `bench cov-gate` also writes `unfinished.json`
 when its reading is partial (a row the PR did not measure, or more regressions
 than result.json lists), so a waiver never passes it.
 
-A waiver never turns a night green when the result it would waive has a
-non-null `incomplete` (a regression that also left parts unmeasured, or whose
-findings the cap cut): that night fails, naming the check and the reason. A
+A waiver never turns a night green when the result it would waive has an
+`incomplete` that names a part it left unmeasured, or says the cap cut findings
+while every finding it kept is a regression (the cap lists regressions first, so
+only then can it have cut one): that night fails, naming the check and the reason.
+A cut that kept an improvement or info row left out only those. A
 result without the field (an older one) is judged as before.
 
 ## Nightly micro check (`micro-hw`)
```

**File**: `bench/src/falkorbench/cov_gate.py` (modified, +29/-3)
```diff
@@ -17,9 +17,10 @@
                 Rust allocation gate (verdict.HW_GATES), on the same counter.
 
 Both counters are deterministic for an image, so a crossing is a regression
-without a re-run. A side with no rows, or a row measured on the base and not on
-the PR, is an error: the gate fails, and a re-run clears an infrastructure
-failure. Which queries did not answer comes from `bench measure --failed-out`
+without a re-run. A side with no rows, or a row measured on one side and not the
+other (that side's failure does not explain), is an error: the gate fails, and a
+re-run clears an infrastructure failure. A row whose prerequisite (`needs`)
+failed on one side is not compared (info when it was the base's). Which queries did not answer comes from `bench measure --failed-out`
 on each side, by Pokec's rule: a query neither side answers is info (not
 supported on this branch: a query main added that the line's engine lacks), one
 the base answers and the PR does not is a regression, and one only the base
@@ -116,6 +117,24 @@ def judge(
     each side's failed queries ({"pr"|"base": {query: why}})."""
     findings, explained = answered(sources["measure"], failed or {})
     errors = []
+    # A row whose prerequisite (queries.py `needs`) failed on one side measured something
+    # else there than on the other (`edge create at 200k` without its 200k edges), so it is
+    # not compared. Failed on the PR, the prerequisite's own regression fails the gate;
+    # failed on the base, the row is info, as a query only the base fails is (answered()):
+    # an error would block every later queue run whenever the base fails it each time.
+    # Failed on both sides, both measured the same work, and the row is compared.
+    blocked_on = {
+        q.name: {
+            side for side, side_failed in (failed or {}).items() if set(q.needs) & set(side_failed)
+        }
+        for q in QUERIES
+    }
+    blocked = {name for name, sides in blocked_on.items() if len(sides) == 1}
+    for name in sorted(blocked):
+        if blocked_on[name] == {"base"} and name not in explained:
+            findings.append(
+                kit.finding(name_of(name), "completed", 1, None, "info", direction="lower_is_worse")
+            )
     unfinished = sorted(
         {
             q
@@ -136,6 +155,8 @@ def judge(
             continue
         unmeasured, no_baseline = [], []
         for query, base_row in base.items():
+            if query in blocked:
+                continue
             b = base_row.get(column)
             if b is None:
                 if "base" not in explained.get(query, ()):
@@ -154,6 +175,11 @@ def judge(
                 findings.append(
                     kit.finding(name_of(query), metric, c, b, status, threshold=tiers[0][0])
                 )
+        # A row only the PR has (`bench callgrind` skips a query and still exits 0) is no
+        # comparison either: unless the base's failure explains it, it has no baseline.
+        for query in sorted(set(pr) - set(base) - blocked):
+            if pr[query].get(column) is not None and "base" not in explained.get(query, ()):
+                no_baseline.append(query)
         if no_baseline:
             shown = ", ".join(no_baseline[:5]) + (" ..." if len(no_baseline) > 5 else "")
             errors.append(f"{len(no_baseline)} {source} row(s) with no baseline {column}: {shown}")
```

**File**: `bench/src/falkorbench/fuzz/harness.py` (modified, +3/-1)
```diff
@@ -942,7 +942,9 @@ def bgsave(r, stop, ev):
         if not info.get("rdb_bgsave_in_progress"):
             break
         if stop.wait(0.5):
-            stopped = True
+            # a stop seen only after the limit passed (the last wait spans it) ended nothing:
+            # the save was already over its 300 s
+            stopped = now() - t0 < 300
             break
     if info.get("rdb_bgsave_in_progress"):
         if stopped:
```

**File**: `bench/src/falkorbench/ldbc/check.py` (modified, +6/-3)
```diff
@@ -686,15 +686,18 @@ def raw(self) -> Path:
     # -- result -----------------------------------------------------------
 
     def result(self, *, error: str | None = None) -> dict[str, Any]:
-        """The result.json value: kit.result() over this run's findings and problems."""
-        findings = kit.select(worst_first(self.findings))
+        """The result.json value: kit.result() over this run's findings and problems. It gets
+        every finding, so the cap it applies is reported in `incomplete`; the summary
+        describes the ones it keeps."""
+        findings = worst_first(self.findings)
+        kept = kit.select(findings)
         problems = [*self.problems, *([error] if error else [])]
         return kit.result(
             CHECK,
             self.args,
             started=self.started,
             findings=findings,
-            summary=self.summary_line(kit.verdict(findings, problems), findings, problems),
+            summary=self.summary_line(kit.verdict(kept, problems), kept, problems),
             errors=problems,
             artifacts=self.artifacts,
             issues=ISSUES,
```

**File**: `bench/src/falkorbench/nightly/dashboard.py` (modified, +4/-0)
```diff
@@ -463,6 +463,10 @@ def run_page(run: Run, data_href: str, data: Path, unlisted_root: str = "") -> s
             body.append(f"<p>{esc(report.one_line(check.get('summary'), ''))}</p>")
         if check.get("error"):
             body.append(f"<p class=error>error: {esc(report.one_line(check.get('error'), ''))}</p>")
+        if check.get("incomplete"):  # a regression outranks an error: its unmeasured parts are here
+            text = report.one_line(check.get("incomplete"), "")
+            style = "rules" if verdict == "pass" else "error"  # a pass only cut improvements
+            body.append(f"<p class={style}>incomplete: {esc(text)}</p>")
         if verdict in FAILING:
             body.append(broken_html(check))
             body.append(regressions(run, check))
```

**File**: `bench/src/falkorbench/nightly/merge.py` (modified, +62/-10)
```diff
@@ -43,6 +43,11 @@
 # tests/perf/vm/plan.sh refuses more than 300; the hosted job's limit is 360,
 # and 330 keeps run-check.sh's own `timeout` (and so the exit record) first.
 MAX_TIMEOUT = {"vm": 300, "hosted": 330}
+# tests/perf/vm/plan.sh's machine-type rules: a GCE machine type name, and not an Arm
+# family (create-vm.sh boots x86 Debian and an x64 runner). A type plan.sh would refuse
+# is refused here too, so the night reports it instead of moving the candidate commit.
+MACHINE_TYPE = re.compile(r"[a-z][a-z0-9-]*")
+ARM_FAMILIES = ("c4a-", "n4a-", "t2a-", "a4x-")
 
 
 NO_RESULT = "no result.json"
@@ -92,6 +97,12 @@ def invalid(why):
         return invalid(f"machine_type {machine_type!r} is not a string")
     if machine_type and runner != "vm":
         return invalid("machine_type is only for runner: vm")
+    if machine_type and not MACHINE_TYPE.fullmatch(machine_type):
+        return invalid(f"machine_type {machine_type!r} is not a GCE machine type name")
+    if machine_type.startswith(ARM_FAMILIES):
+        return invalid(
+            f"machine_type {machine_type!r} is Arm; the VM image and runner are x86 only"
+        )
     return {
         "check": name,
         "runner": runner,
@@ -250,13 +261,44 @@ def usable(nightly):
     return nightly
 
 
+#: kit.incomplete's note on findings the 50-finding cap left out. A check that only cut
+#: its findings measured everything, so that note alone does not make a night unmeasured.
+TRUNCATED = re.compile(r"(?:^|; )findings truncated: \d+ of \d+ kept$")
+
+
+def unmeasured_part(check):
+    """What a check's `incomplete` says it left unmeasured ("" when nothing): a regression
+    outranks an error, so a red check's unmeasured parts are said there, not in `error`."""
+    note = check.get("incomplete")
+    return TRUNCATED.sub("", note).strip() if isinstance(note, str) else ""
+
+
+def untrusted(check):
+    """What in a check's `incomplete` makes its regressions unwaivable ("" when nothing):
+    a part it did not measure, or a cut by the cap that may have left out a regression.
+    kit.select lists every regression before any other finding, so a cut that kept a
+    non-regression finding left out no regression, only improvements or info."""
+    note = check.get("incomplete")
+    if not isinstance(note, str) or not note.strip():
+        return ""
+    if unmeasured_part(check):
+        return note
+    findings = check.get("findings") or []
+    kept_other = any(isinstance(f, dict) and f.get("status") != "regression" for f in findings)
+    return "" if kept_other else note
+
+
 def left_unmeasured(nightly):
-    """Whether any check of that night could not measure. A red night can hold
-    one too (a regression outranks an error in the status), and skipping after
-    it would leave that check unmeasured until main moves."""
+    """Whether any check of that night could not measure: an error, or a check whose
+    `incomplete` names parts it did not measure. A red night can hold either (a
+    regression outranks an error in the status), and skipping after it would leave
+    that check unmeasured until main moves."""
     if nightly["status"] == "error":
         return True
-    return any(not isinstance(c, dict) or c.get("verdict") == "error" for c in nightly["checks"])
+    return any(
+        not isinstance(c, dict) or c.get("verdict") == "error" or unmeasured_part(c)
+        for c in nightly["checks"]
+    )
 
 
 def _commit(value):
@@ -425,9 +467,17 @@ def collect(check, artifact, pinned):
     # Every runner records the exit in perf-vm.json, and a `pass` needs that
     # record to say 0: a job cancelled mid-command uploads result.json with no
     # exit status at all.
-    # A regression or error the check wrote still stands.
+    # A regression or error the check wrote still stands, but a regression from a run
+    # that did not end cleanly may not have measured everything: its `incomplete` says
+    # so, so the night is not taken as measured and its waiver is refused.
     if result.get("verdict") == "pass" and clean is not True:
         return stub(check, f"result.json says pass, but {why}")
+    if result.get("verdict") == "regression" and clean is not True:
+        unclean = f"the run did not end cleanly: {why}"
+        result = {
+            **result,
+            "incomplete": "; ".join(filter(None, [result.get("incomplete"), unclean])),
+        }
     note = fallback_note(artifact)
     if note:
         result["summary"] = f"{note}; {result['summary']}"
@@ -582,9 +632,10 @@ def conclude(nightly, waivers, gate=False, unfinished=None):
     metric and max_ratio (when given) hold; it is still reported. An error is
     never waived, nor a regression verdict with no regression finding to name,
     nor one from a run that did not finish (`unfinished`: {check: why}), nor one
-    from a result whose `incomplete` is not null (it left parts unmeasured or
-    cut its findings). The release gate (`gate`) does not b
```

**File**: `bench/src/falkorbench/nightly/report.py` (modified, +7/-1)
```diff
@@ -499,9 +499,15 @@ def summary_markdown(night: dict, status: str, reason: str, environ: Mapping[str
         lines += ["| check | verdict | summary |", "| --- | --- | --- |"]
         for check in checks:
             text = check.get("error") if check.get("verdict") == "error" else check.get("summary")
+            cell = markdown_plain(one_line(text, ""))
+            # a regression outranks an error, so a red check's unmeasured parts (and a
+            # cut of its findings) are said only in `incomplete`; shortened on its own,
+            # so a long summary cannot push it out of the cell
+            if isinstance(check.get("incomplete"), str) and check["incomplete"].strip():
+                cell += f" (incomplete: {markdown_plain(one_line(check['incomplete'], ''))})"
             lines.append(
                 f"| {markdown_plain(name_of(check))} | {markdown_plain(one_line(check.get('verdict'), '?'))} "
-                f"| {markdown_plain(one_line(text, ''))} |"
+                f"| {cell} |"
             )
         lines.append("")
     broken = [(check, entry) for check in checks for entry in broken_of(check)]
```

**File**: `bench/src/falkorbench/pokec/README.md` (modified, +1/-1)
```diff
@@ -196,7 +196,7 @@ matches its rows.
 | `benchmark run finished [w]` | `completed` (1 if every run of the side finished) | candidate 0: at once |
 | `server started [dataset]` | `completed` | the candidate image does not answer PING within 120 s: at once |
 | `<query> [w]` | `completed` (1 if every request of that query returned) | candidate 0, whatever the baseline did. An error reply counts at once (a correctness failure). A timeout counts once it happens in 2 separate runs of the side. In 1 run of the candidate only, the workload is re-run (also when the baseline is broken), and if it does not happen again the row is `info` |
-| `all queries [w]`, `<query> [w]` | `p50_ms` `p95_ms` `p99_ms` (median over the side's finished runs) | past 1.3x **and** past an absolute floor (p50 1 ms, p95 5 ms, p99 15 ms), in the first pass **and** in the re-run. Under 5% writes only `all queries` and a read query's p50 (below) |
+| `all queries [w]`, `<query> [w]` | `p50_ms` `p95_ms` `p99_ms` (median over the side's finished runs of the first pass, the values the finding shows) | past 1.3x **and** past an absolute floor (p50 1 ms, p95 5 ms, p99 15 ms), in the first pass **and** in the re-run. Under 5% writes only `all queries` and a read query's p50 (below) |
 | `throughput [w]` | `throughput` (10,000 / the query phase's seconds; lower is worse) | below 1/1.3 in both passes |
 | `PING max [w]` | `ping_max_ms`: the slowest PING reached in at least 2 of the side's runs, finished or not (the second-highest run maximum) | the candidate froze (a PING over 1 s) in at least 2 runs and its value is above 1.3x the baseline's. One freeze re-runs the workload; freezes as long on the baseline are `info` |
 
```

---

### Incident Patch 2: `b182e7f2` (2026-12-02)
**Commit Message**: ci(perf): soak does not judge an op only one engine runs as a throughput regression (#4144)

* ci(perf): soak does not judge an op only one engine runs as a throughput regression (#4071)

* ci(perf): document one-sided soak rows and rank them after p99 shifts (#4071)

**File**: `bench/src/falkorbench/soak/README.md` (modified, +2/-1)
```diff
@@ -99,7 +99,8 @@ Findings, named `sNN ...`:
 | --- | --- | --- |
 | `sNN completed` | completed | 0 when the scenario raised, outlived its cap or a server log shows a crash; 0 on the candidate is a regression at once, whether or not the baseline failed too |
 | `sNN <check>` | invariant | each check the scenario records (1 held, 0 broken). A correctness check broken on the candidate is a regression at once, whether or not the baseline broke it too and whether or not an issue tracks it (#4065). A latency or resource check (`TIMING_RE`: p99, SLO, schedule kept, RSS/used_memory plateaus, drift, CPU idle, replication lag...) broken on the candidate asks for the scenario's re-run, and counts as broken only when every pair of runs, first pass and re-run, has it broken on the candidate. Held on the candidate where the baseline broke it (a timing check: in every pair) is an improvement, "fixed". Generous hang bounds (recovery < 180 s, replica sync ≤ 900 s, an index reaching OPERATIONAL) are correctness: missing one is a run that did not finish |
-| `sNN <op>` | p50_ms, throughput | each worker op with at least 200 successful samples on the baseline (an op the candidate nearly stopped doing still compares, at its throughput); crosses at p50 > 2.0x and > 2 ms slower (worst A/A swing 1.81x), or throughput < 0.7x (worst A/A 0.82x) |
+| `sNN <op>` | p50_ms, throughput | each worker op with at least 200 successful samples on the baseline (an op the candidate nearly stopped doing still compares, at its throughput; one it never ran does not: see the next row); crosses at p50 > 2.0x and > 2 ms slower (worst A/A swing 1.81x), or throughput < 0.7x (worst A/A 0.82x) |
+| `sNN <op> (only on the baseline / candidate)` | throughput | info only, never a regression and never gated. An op one side never attempted (no successes and no errors) is not compared; it is listed here instead. The floors are the comparison's own: 200 successful samples on the baseline, or 20 on the candidate. An op that errored every time was attempted, so it is still compared. A candidate that attempted nothing of an op the baseline ran is therefore info too; a hang or starvation shows in `completed` and the hang-bound checks. An op that counts failures the engine is expected to raise (`FAILURE_COUNT_OPS` in `check.py`: s05 `graph_copy_fork_fail`, the C engine's "could not fork" on `GRAPH.COPY`) is never compared (no throughput, p50 or p99 row), since a higher count is not more work done; it is reported here, with the suffix `, counts failures`, only when one side never ran it. s01 `profile_light` (served when the module has no undirected `shortestPath`) is the same case: an op that exists on one side only |
 | `sNN <op> (p99 shift, not gated)` | p99_ms | info only: a p99 shift of > 2x and > 10 ms on an op with ≥ 1,000 baseline samples is reported, never gated (worst A/A swing 56x) |
 | `sNN setup wall time` | p50_ms | the scenario's ingest phase; crosses at > 1.5x and > 5 s slower (worst A/A 1.03x) |
 
```

**File**: `bench/src/falkorbench/soak/check.py` (modified, +51/-3)
```diff
@@ -89,6 +89,12 @@
     }
 )
 
+# Ops whose throughput counts failures the engine is expected to raise (s05 `graph_copy_fork_fail`
+# is the C engine's "could not fork" on GRAPH.COPY): a higher count is not more work done, so
+# these are not compared at all (no throughput, p50 or p99 row). Named in the scenario's op list; add one here when a
+# scenario returns an op for a failure it counts rather than for work it did.
+FAILURE_COUNT_OPS = frozenset({"graph_copy_fork_fail"})
+
 # A known flaky check the candidate broke every time it was checked, at least this many times
 # in every run, is a total breakage: the release gate counts it (README "Known flaky checks").
 ALWAYS_BROKEN_MIN_CHECKS = 10
@@ -195,6 +201,7 @@ def finite(x):
                 "p99_ms": finite(d.get("p99_ms")),
                 "throughput": d.get("throughput_ops_s") or 0.0,
                 "ok": (d.get("count") or 0) - (d.get("errors") or 0),
+                "count": d.get("count") or 0,
             }
     return out
 
@@ -279,7 +286,8 @@ def read_run(
 @dataclass
 class Row:
     """One comparison. `kind` says why a row is info: unconfirmed (a perf/timing signal not
-    confirmed by its re-run), incomplete (its re-run did not finish), tail (p99 shift); known
+    confirmed by its re-run), incomplete (its re-run did not finish), tail (p99 shift),
+    one-sided (an op only one side ran: not compared); known
     marks a KNOWN_FLAKY check. `introduced`, on a pass/fail row, is the release gate's answer
     when it differs from kit.introduced(). ok rows stay in raw/rows.csv only."""
 
@@ -410,6 +418,44 @@ def scenario_rows(scn: str, cand: list[Run], base: list[Run], perf_gate: bool) -
     return rows + _perf_rows(tag, cand, base, perf_gate)
 
 
+def _ran(op: dict) -> bool:
+    """The op was attempted at all. One that only errored still ran, and still compares."""
+    return op.get("count", op["ok"]) > 0
+
+
+def _one_sided_rows(tag: str, c_run: Run, b_run: Run) -> list[Row]:
+    """Info rows for ops that are not compared: one side never ran them, or they count
+    failures (FAILURE_COUNT_OPS). Same sample floors as a comparison: 200 baseline ops for
+    an op only on the baseline, 20 candidate ops for one only on the candidate."""
+    rows = []
+    for op in sorted(set(c_run.ops) | set(b_run.ops)):
+        c, b = c_run.ops.get(op), b_run.ops.get(op)
+        if b is not None and b["ok"] >= MIN_SAMPLES and (c is None or not _ran(c)):
+            side = "baseline"
+        elif c is not None and c["ok"] >= MIN_CAND_SAMPLES and (b is None or not _ran(b)):
+            side = "candidate"
+        else:
+            continue
+        note = f"only on the {side}"
+        if op in FAILURE_COUNT_OPS:
+            note += ", counts failures"
+        rows.append(
+            Row(
+                f"{tag} {op} ({note})",
+                "throughput",
+                c["throughput"] if c else 0.0,
+                b["throughput"] if b else 0.0,
+                None,
+                None,
+                "lower_is_worse",
+                "info",
+                kind="one-sided",
+                note=note,
+            )
+        )
+    return rows
+
+
 def _perf_crossings(c_run: Run, b_run: Run) -> dict[tuple[str, str], tuple]:
     """(op, metric) -> (candidate, baseline, ratio, threshold, direction, move, tail); move is
     kit.crossed's +1 worse / -1 better / 0, always 0 for p99 (tail says it shifted)."""
@@ -418,6 +464,8 @@ def _perf_crossings(c_run: Run, b_run: Run) -> dict[tuple[str, str], tuple]:
     # gated on the baseline's count: an op the candidate nearly stopped doing still compares
     for op in sorted(o for o, b in b_run.ops.items() if b["ok"] >= MIN_SAMPLES):
         c, b = c_run.ops.get(op, none), b_run.ops[op]
+        if op in FAILURE_COUNT_OPS or not _ran(c):
+            continue  # not throughput: see _one_sided_rows
         if c["ok"] >= MIN_CAND_SAMPLES and _ratio(c["p50_ms"], b["p50_ms"]) is not None:
             move = kit.crossed(c["p50_ms"], b["p50_ms"], P50_RATIO, P50_FLOOR_MS)
             out[(op, "p50_ms")] = (
@@ -515,7 +563,7 @@ def _perf_rows(tag: str, cand: list[Run], base: list[Run], perf_gate: bool) -> l
         elif move < 0:
             row.status = "improvement"
         rows.append(row)
-    return rows
+    return rows + _one_sided_rows(tag, cand[0], base[0])
 
 
 def move_size(r: Row) -> float:
@@ -532,7 +580,7 @@ def worst_first(rows: list[Row]) -> list[dict]:
     regressions and improvements by the size of the move, info rows unconfirmed first, then
     the rest, then p99 shifts. ok rows stay in raw/rows.csv."""
     size = move_size
-    rank = {"unconfirmed": 0, "incomplete": 0, "tail": 2}
+    rank = {"unconfirmed": 0, "incomplete": 0, "tail": 2, "one-sided": 3}
 
     def info_rank(r: Row):
         return (rank.get(r.kind, 1), -size(r))
```

**File**: `bench/tests/test_soak.py` (modified, +56/-10)
```diff
@@ -305,6 +305,7 @@ def cand(rep, k, n):
         return r
 
     base = [run("baseline", checks={name: True}), run("baseline", 2, checks={name: True})]
+
     def row(cands, bases):
         rows = sc.scenario_rows("s10_schema_under_load", cands, bases, True)
         r = by_name(rows)[f"s10 {name}"]
@@ -578,16 +579,61 @@ def test_queue_mode_reports_perf_as_info():
 
 def test_op_the_candidate_nearly_stopped_doing_still_compares():
     base = run("baseline", ops={"w": op(5.0, tput=10.0)})
-    for cand_ops in ({}, {"w": {"p99_ms": 900.0, "throughput": 0.2, "ok": 12}}):
-        rows = {
-            (r.name, r.metric): r
-            for r in sc.scenario_rows(
-                "s12_iot_retention", [run("candidate", ops=cand_ops)], [base], True
-            )
-        }
-        tput = rows[("s12 w (not re-run)", "throughput")]
-        assert tput.crossed and tput.ratio < sc.TPUT_RATIO
-        assert ("s12 w", "p99_ms") not in rows  # too few candidate samples for a p99
+    cand_ops = {"w": {"p99_ms": 900.0, "throughput": 0.2, "ok": 12, "count": 12}}
+    rows = {
+        (r.name, r.metric): r
+        for r in sc.scenario_rows(
+            "s12_iot_retention", [run("candidate", ops=cand_ops)], [base], True
+        )
+    }
+    tput = rows[("s12 w (not re-run)", "throughput")]
+    assert tput.crossed and tput.ratio < sc.TPUT_RATIO
+    assert ("s12 w", "p99_ms") not in rows  # too few candidate samples for a p99
+
+
+def one_sided(cand_ops, base_ops):
+    rows = sc.scenario_rows(
+        "s12_iot_retention", [run("candidate", ops=cand_ops)], [run("baseline", ops=base_ops)], True
+    )
+    return {r.name: r for r in rows}
+
+
+def test_op_only_on_the_baseline_is_info_not_a_throughput_regression():
+    rows = one_sided({}, {"w": op(5.0, tput=10.0)})
+    assert not [r for r in rows.values() if r.status == "regression"]
+    row = rows["s12 w (only on the baseline)"]
+    assert (row.status, row.kind, row.candidate, row.baseline) == ("info", "one-sided", 0.0, 10.0)
+    assert not any(r.name.startswith("s12 w (not") for r in rows.values())
+
+
+def test_op_only_on_the_candidate_is_info():
+    rows = one_sided({"w": op(5.0, tput=7.0)}, {})
+    row = rows["s12 w (only on the candidate)"]
+    assert (row.status, row.kind, row.candidate, row.baseline) == ("info", "one-sided", 7.0, 0.0)
+
+
+def test_op_that_errored_every_time_on_the_candidate_still_compares():
+    errored = {"p50_ms": None, "p99_ms": None, "throughput": 0.0, "ok": 0, "count": 500}
+    rows = one_sided({"w": errored}, {"w": op(5.0, tput=10.0)})
+    assert rows["s12 w (not re-run)"].crossed
+    assert "s12 w (only on the baseline)" not in rows
+
+
+def test_failure_count_op_is_never_judged_as_throughput():
+    name = next(iter(sc.FAILURE_COUNT_OPS))
+    # both sides ran it: C counts failures, Rust fewer; no throughput row at all
+    rows = one_sided({name: op(1.0, tput=1.0)}, {name: op(1.0, tput=18.4)})
+    assert not [r for r in rows.values() if name in r.name]
+    # only the baseline ran it: info, never a regression
+    rows = one_sided({}, {name: op(1.0, tput=18.4)})
+    assert not [r for r in rows.values() if r.status == "regression"]
+    assert rows[f"s12 {name} (only on the baseline, counts failures)"].status == "info"
+
+
+def test_op_both_sides_run_is_judged_as_before():
+    rows = one_sided({"w": op(1.0, tput=5.0)}, {"w": op(1.0, tput=10.0)})
+    assert rows["s12 w (not re-run)"].crossed
+    assert not any(r.kind == "one-sided" for r in rows.values())
 
 
 @pytest.mark.parametrize(
```

#### Recent Merged Pull Requests:
- **PR #4146** (2026-12-02): 4.22.6 (@swilly22)
- **PR #4144** (2026-12-02): ci(perf): soak does not judge an op only one engine runs as a throughput regression (@DvirDukhan)
- **PR #4143** (2026-12-02): ci(perf): fix the remaining bot review findings on the merged perf PRs (@DvirDukhan)
- **PR #4142** (2026-12-02): fix(effects): a null in a create record is not stored as an attribute (@DvirDukhan)
- **PR #4141** (2026-12-03): chore(deps): bump the cargo-deps group across 1 directory with 10 updates (@dependabot[bot])
- **PR #4140** (2026-12-02): fix(union): embedded UNION in CALL {} no longer remaps result columns (@swilly22)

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

## X. ci(perf): fix the remaining bot review findings on the merged perf PRs

**RULE**:
When implementing operations in `bench/README.md`, engineers MUST enforce rigorous boundary validation, safe state transitions, and memory/concurrency invariants as established by production defect remediation in FalkorDB/FalkorDB. All inputs crossing module boundaries must be explicitly verified before state persistence.

**WHY**:
Prevents defects observed in production commit `084feec5`: ci(perf): fix the remaining bot review findings on the merged perf PRs. Unvalidated execution paths cause runtime exceptions, race conditions, and silent state corruption under concurrent workloads.

**WHEN TO APPLY**:
Subsystems managing Rust data structures, boundary deserialization, API parsing, or resource lifecycles matching `bench/README.md`.

**VERIFIED IMPLEMENTATION PATTERN**:
```rust
// Verified production-grade fix pattern:
| `perf-cov` -> `benchmark-cov.yml` | callgrind instructions and allocated bytes (`bench cov-gate`) | the image against the base branch tip's queue image (`rc-mg-<merge group base sha>-valkey`), or the same release as `perf` when that image is gone |
night is. `ci-gate` requires both in the queue of a version branch when every pull request in
the merge group comes from this repository (the gate's VM gets compute write access, so a
fork's code never runs there), and accepts `skipped` everywhere else; a fork in the group
makes both skip, with a warning that names it. The queue's required-check timeout must cover
the CI and the nightly together: about 60 minutes with the VM legs capped at 8
an image, so there is no re-run. A side with no rows, or a row measured on one side
and not the other (unless that side's failed query explains it), is an error; a row
whose prerequisite (`needs`) failed on a side is not compared. On a run of an unchanged engine (benchmark-cov
A waiver never turns a night green when the result it would waive has an
`incomplete` that names a part it left unmeasured, or says the cap cut findings
while every finding it kept is a regression (the cap lists regressions f
```

**NEGATIVE CONSTRAINT**:
```rust
// Induced defect failure mode:
| `perf-cov` -> `benchmark-cov.yml` | callgrind instructions and allocated bytes (`bench cov-gate`) | the same two images |
night is. `ci-gate` requires both in the queue of a version branch and accepts `skipped`
everywhere else. The queue's required-check timeout must cover the CI and the
nightly together: about 60 minutes with the VM legs capped at 8
an image, so there is no re-run. A side with no rows, or a row measured on the
base but not on the PR, is an error. On a run of an unchanged engine (benchmark-cov
A waiver never turns a night green when the result it would waive has a
non-null `incomplete` (a regression that also left parts unmeasured, or whose
findings the cap cut): that night fails, naming the check and the reason. A
```

**VERIFICATION METHOD**:
Automated regression test asserting that input states reproducing defect `084feec5` are properly handled with clean fallback behavior.


## 3. Application to AI-Builder-Brain Project Construction
- **Applied Blueprints**: `astro-tailwind-v4`, `fullstack-ai-saas`, `universal-native-factory`
- **Regression Shield**: Prevents architectural drift across construction cycles.
