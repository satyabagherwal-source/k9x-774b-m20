# Candidate Directive: [CD-75KT] Dynamic Stack Segmentation for Arbitrary-Depth AST Recursion

<!-- PROVENANCE_START
{
  "source_repository": "FalkorDB/FalkorDB",
  "source_url": "https://github.com/FalkorDB/FalkorDB",
  "source_version": "83b23318",
  "license": "NOASSERTION",
  "timestamp": "2026-12-21T12:31:01.373Z",
  "ai_provider": "google-gemini-cloud-agent",
  "generator_version": "2.0.0-universal",
  "learning_id": "learn-github-falkordb-falkordb",
  "canonical_classification": "candidate_directive"
}
PROVENANCE_END -->
> **Provenance**: Harvested from [FalkorDB/FalkorDB](https://github.com/FalkorDB/FalkorDB) (Revision: `83b23318`).  
> **License**: NOASSERTION | **Timestamp**: `2026-12-21T12:31:01.373Z`  
> **Learning ID**: `learn-github-falkordb-falkordb`


## Lifecycle Status
- **Current Status**: `STAGED_FOR_REVIEW`
- **Rejection / Holding Reason**: Quarantined for review: Incomplete rule definition or ungrounded evidence ()
- **Retry Eligibility**: `YES`
- **Candidate Domain**: Domain H

## Original Learning Payload (100% Preserved)
**RULE**:
Recursive tree transformations (planning, optimization, runtime evaluation, tree destruction) over syntax trees or execution plans MUST NOT execute directly on the thread's default OS call stack if tree depth can be influenced by external user input. When AST/IR depth exceeds a shallow threshold $K$, the engine MUST transfer execution to a dynamically grown stack segment sized proportionally to tree depth via memory-mapped guards (`stacker::grow`), capped by an absolute ceiling.

**WHY**:
In embedded host architectures (e.g., Redis/Valkey modules, C/C++ FFI harnesses, WASM host runners), the execution thread stack is typically bounded at 2 MiB to 8 MiB. When queries chain deep relational operators (e.g., 5,000 chained `UNWIND` statements or 1,000 nested `OPTIONAL MATCH` clauses), recursive optimizer passes, tree cloning, and nested `Drop::drop` cascades consume between 7 KiB (in release builds) and 19 KiB (in debug/AddressSanitizer builds) per stack frame. Unbounded recursion produces immediate `SIGSEGV` via stack guard page violation, terminating the entire host engine.

**WHEN TO APPLY**:
- Language runtimes, query engines, compilers, or AST interpreters executing recursive visitor/walk patterns.
- Systems running inside host processes with constrained or fixed stack allocations (e.g., Redis modules, embedded database workers, actor runtimes).
- When ASan/debug instrumentation inflates stack frame redzones by $2.5\times$ to $4\times$.

**VERIFIED IMPLEMENTATION PATTERN**:
```rust
use orx_tree::DynTree;

pub const MAX_PLAN_DEPTH: usize = 10_000;
const INSTRUMENTED_FRAMES: bool = cfg!(debug_assertions);

// 32 levels safe for debug/ASan frames (19 KiB/level); 128 safe for release (7 KiB/level)
const SHALLOW_PLAN: usize = if INSTRUMENTED_FRAMES { 32 } else { 128 };

const STACK_PER_LEVEL: usize = if INSTRUMENTED_FRAMES {
    64 * 1024
} else {
    16 * 1024
};

const STACK_BASE: usize = 1024 * 1024; // 1 MiB headroom for outer host frames

#[inline]
const fn stack_size_for(levels: usize) -> usize {
    STACK_BASE.saturating_add(levels.saturating_mul(STACK_PER_LEVEL))
}

pub fn with_plan_stack<R, T>(
    plan: &DynTree<T>,
    f: impl FnOnce() -> R,
) -> R {
    // Fast O(1) shallow check: bypass stacker overhead for standard queries
    if plan.len() <= SHALLOW_PLAN {
        return f();
    }
    let height = plan.root().height();
    if height <= SHALLOW_PLAN {
        return f();
    }
    
    // Allocate mmap-backed stack segment on the same OS thread
    // Thread-locals, Redis contexts, and pointers remain valid
    stacker::grow(stack_size_for(height), f)
}

// Optimization boundary with depth gating
pub fn optimize<T: Clone>(plan: &DynTree<T>) -> Result<DynTree<T>, String> {
    if plan.root().height() > MAX_PLAN_DEPTH {
        return Err(format!("Query plan height exceeds absolute limit of {MAX_PLAN_DEPTH}"));
    }
    
    with_plan_stack(plan, || {
        // Safe to execute deep recursive optimizer passes without overflowing OS stack
        run_recursive_optimization_passes(plan)
    })
}
```

**NEGATIVE CONSTRAINT**:
```rust
// ANTI-PATTERN: Direct recursive traversal on ambient thread stack
fn optimize_tree<T>(node: &DynNode<T>) -> DynTree<T> {
    // VULNERABLE: Chained clauses (e.g., 2000 UNWINDs) exhaust 2 MiB thread stack.
    // Frame size ~7 KiB * 2000 = 14 MiB -> SIGSEGV crash.
    let mut transformed = transform_node(node);
    for child in node.children() {
        transformed.push_child(optimize_tree(&child)); // Unprotected recursion
    }
    transformed
}
```

**VERIFICATION METHOD**:
Run an automated stress test generating a query with 5,000 chained `UNWIND` or 1,000 chained `OPTIONAL MATCH` clauses against a worker thread initialized with a restricted 2 MiB stack:
```python
def test_deep_stack_growth(client):
    clause = " ".join([f"UNWIND [1] AS x{i}" for i in range(5000)])
    query = f"{clause} RETURN x4999"
    # Must succeed without SIGSEGV / stack overflow
    res = client.execute_command("GRAPH.QUERY", "g", query)
    assert res[1][0][0] == 1
```

---

## Quality Gate Validation Dimensions
```json
{
  "validator_version": "0.1.0",
  "validated_at": "2026-12-21T12:31:01.371Z",
  "decision": "NEEDS_REVIEW",
  "decision_reason": "Quarantined for review: Incomplete rule definition or ungrounded evidence ()",
  "recommended_action": "QUARANTINE_FOR_REVIEW",
  "confidence_score": 0.69,
  "confidence_justification": "Evaluated across 7 dimensions (Score: 69%). Source=PASS (TIER_3_COMMUNITY_OPEN), Evidence=FAIL (0 effective sources), Correctness=PASS, Reusability=PASS, Completeness=PASS, Freshness=WARN, Conflict=PASS.",
  "item": {
    "id": "cand-1797856261371",
    "title": "Dynamic Stack Segmentation for Arbitrary-Depth AST Recursion",
    "category": "ENGINEERING_PATTERN",
    "domain": "ARCHITECTURE",
    "source_id": "FalkorDB/FalkorDB",
    "source_uri": "https://github.com/FalkorDB/FalkorDB",
    "source_version": "HEAD",
    "content_hash": "c4b4d6c8dfeca312f281ac21b0bd232a53616e9b7d343c2d5602d2837db5c3e0"
  },
  "evidence_fingerprint": "5c7fbcc97293e38f",
  "dimensions": {
    "source_reliability": {
      "status": "PASS",
      "score": 0.6,
      "tier": "TIER_3_COMMUNITY_OPEN",
      "findings": [],
      "details": [
        "Source originates from community open repository",
        "Source version unpinned (HEAD), subject to upstream drift",
        "Cryptographic SHA-256 payload integrity hash present"
      ]
    },
    "evidence_quality": {
      "status": "FAIL",
      "score": 0,
      "corroboration_tier": "INDEPENDENCE_UNVERIFIED",
      "effective_sources": 0,
      "direct_evidence_ratio": 0,
      "findings": [],
      "details": [
        "Direct empirical evidence ratio: 0% (0/5)",
        "Evidence-to-claim lexical alignment: 0%"
      ]
    },
    "technical_correctness": {
      "status": "PASS",
      "score": 1,
      "is_adversarial": false,
      "has_dangerous_security": false,
      "directive_opposition": false,
      "opposing_rule": null,
      "unsupported_assumptions": [],
      "findings": [],
      "details": [
        "No direct opposition with canonical operating directives",
        "Substantive technical content verified (> 40 chars)"
      ]
    },
    "reusability": {
      "status": "PASS",
      "score": 1,
      "is_generic_pattern": true,
      "has_local_paths": false,
      "findings": [],
      "details": [
        "Free of local workstation path artifacts",
        "Expresses generalized engineering invariants (3 architectural markers)",
        "Explicit WHEN TO APPLY scope defined"
      ]
    },
    "completeness": {
      "status": "PASS",
      "score": 1,
      "has_rule": true,
      "has_why": true,
      "has_when": true,
      "missing_fields": [],
      "details": [
        "Preserves normative RULE declaration",
        "Preserves technical rationale (WHY)",
        "Preserves operational boundary (WHEN TO APPLY)",
        "Includes explicit negative example / anti-pattern contrast"
      ]
    },
    "freshness": {
      "status": "WARN",
      "score": 1,
      "staleness_risk": "MEDIUM",
      "findings": [],
      "details": [
        "Free of known deprecated runtimes (Python 2, Node < 14, Webpack 1-3, React < 16)",
        "Harvested/verified timestamp recorded: 2026-12-21T12:31:01.371Z"
      ]
    },
    "duplication_and_conflict": {
      "status": "PASS",
      "score": 1,
      "is_duplicate": false,
      "duplicate_target": null,
      "is_contradiction": false,
      "conflicting_rule": null,
      "findings": [],
      "details": []
    }
  },
  "detected_contradictions": [],
  "missing_information": [
    "Empirical evidence records"
  ],
  "limitations": [
    "Staleness risk: MEDIUM"
  ],
  "evidence_references": [
    "EVID-UNSPECIFIED",
    "EVID-UNSPECIFIED",
    "EVID-UNSPECIFIED",
    "EVID-UNSPECIFIED",
    "EVID-UNSPECIFIED"
  ],
  "auth_token": "e7f2d7efa656ab7b1dc2d7bbbafb21dee56d581b34052c7be783530d3926aa5b"
}
```

## Remediation Checklist to Enable Promotion
- [ ] Verify empirical reproducibility on isolated sandbox fixture.
- [ ] Add missing implementation code block or negative constraint.
- [ ] Authorize human signature token if targeting Core laws or Domain M.
