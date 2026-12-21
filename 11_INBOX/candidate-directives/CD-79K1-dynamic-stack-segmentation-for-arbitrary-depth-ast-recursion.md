# Candidate Directive: [CD-79K1] Dynamic Stack Segmentation for Arbitrary-Depth AST Recursion

<!-- PROVENANCE_START
{
  "source_repository": "falkordb-falkordb-learnings",
  "source_url": "unknown",
  "source_version": "HEAD",
  "license": "Open-Source",
  "timestamp": "2026-12-21T12:31:06.302Z",
  "ai_provider": "universal-multi-artifact-distributor",
  "generator_version": "2.0.0-universal",
  "learning_id": "LEARN-EVO-falkordb-falkordb-learnings",
  "canonical_classification": "candidate_directive"
}
PROVENANCE_END -->
> **Provenance**: Harvested from [falkordb-falkordb-learnings](unknown) (Revision: `HEAD`).  
> **License**: Open-Source | **Timestamp**: `2026-12-21T12:31:06.302Z`  
> **Learning ID**: `LEARN-EVO-falkordb-falkordb-learnings`


## Lifecycle Status
- **Current Status**: `QUARANTINED_REJECT`
- **Rejection / Holding Reason**: Rejected fail-closed: MISSING_SOURCE_URI: Knowledge has no source URL or locator; NO_EVIDENCE_RECORDS: Knowledge item has zero associated evidence records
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

## Quality Gate Validation Dimensions
```json
{
  "validator_version": "0.1.0",
  "validated_at": "2026-12-21T12:31:06.525Z",
  "decision": "REJECT",
  "decision_reason": "Rejected fail-closed: MISSING_SOURCE_URI: Knowledge has no source URL or locator; NO_EVIDENCE_RECORDS: Knowledge item has zero associated evidence records",
  "recommended_action": "REJECT_FAIL_CLOSED",
  "confidence_score": 0,
  "confidence_justification": "Evaluated across 7 dimensions (Score: 0%). Source=FAIL (UNTRUSTED_EXTERNAL), Evidence=WARN (0 effective sources), Correctness=PASS, Reusability=PASS, Completeness=PASS, Freshness=WARN, Conflict=PASS.",
  "item": {
    "id": "cand-1797856266525",
    "title": "Dynamic Stack Segmentation for Arbitrary-Depth AST Recursion",
    "category": "ENGINEERING_PATTERN",
    "domain": "ARCHITECTURE",
    "source_id": "falkordb-falkordb-learnings",
    "source_uri": "",
    "source_version": "HEAD",
    "content_hash": "ea81887f852b8da6c547670d1a3b403ecb458e293b569dbed2bb93cc79394c67"
  },
  "evidence_fingerprint": "NO_EVIDENCE",
  "dimensions": {
    "source_reliability": {
      "status": "FAIL",
      "score": 0,
      "tier": "UNTRUSTED_EXTERNAL",
      "findings": [
        "MISSING_SOURCE_URI: Knowledge has no source URL or locator"
      ],
      "details": [
        "Source is completely untraceable; origin cannot be verified."
      ]
    },
    "evidence_quality": {
      "status": "WARN",
      "score": 0.2,
      "corroboration_tier": "INDEPENDENCE_UNVERIFIED",
      "effective_sources": 0,
      "direct_evidence_ratio": 0,
      "findings": [
        "NO_EVIDENCE_RECORDS: Knowledge item has zero associated evidence records"
      ],
      "details": [
        "Claim is uncorroborated; relies solely on raw unverified source text."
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
        "Expresses generalized engineering invariants (2 architectural markers)",
        "Explicit WHEN TO APPLY scope defined"
      ]
    },
    "completeness": {
      "status": "PASS",
      "score": 0.85,
      "has_rule": true,
      "has_why": true,
      "has_when": true,
      "missing_fields": [],
      "details": [
        "Preserves normative RULE declaration",
        "Preserves technical rationale (WHY)",
        "Preserves operational boundary (WHEN TO APPLY)"
      ]
    },
    "freshness": {
      "status": "WARN",
      "score": 1,
      "staleness_risk": "MEDIUM",
      "findings": [],
      "details": [
        "Free of known deprecated runtimes (Python 2, Node < 14, Webpack 1-3, React < 16)",
        "Harvested/verified timestamp recorded: 2026-12-21T12:31:06.526Z"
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
    "Source provenance",
    "Empirical evidence records"
  ],
  "limitations": [
    "Staleness risk: MEDIUM"
  ],
  "evidence_references": [],
  "auth_token": "aad3c84b293bbb0561f9508575fa89dbc53e637982164fdc2042a5cfd5e91078"
}
```

## Remediation Checklist to Enable Promotion
- [ ] Verify empirical reproducibility on isolated sandbox fixture.
- [ ] Add missing implementation code block or negative constraint.
- [ ] Authorize human signature token if targeting Core laws or Domain M.
