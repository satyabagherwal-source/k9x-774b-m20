# Candidate Directive: [CD-Q12O] Heap Allocation of Deep Async State Machines via Non-Inlined Constructor Wrappers

<!-- PROVENANCE_START
{
  "source_repository": "apache-maka-learnings",
  "source_url": "unknown",
  "source_version": "HEAD",
  "license": "Open-Source",
  "timestamp": "2026-12-25T09:08:25.740Z",
  "ai_provider": "universal-multi-artifact-distributor",
  "generator_version": "2.0.0-universal",
  "learning_id": "LEARN-EVO-apache-maka-learnings",
  "canonical_classification": "candidate_directive"
}
PROVENANCE_END -->
> **Provenance**: Harvested from [apache-maka-learnings](unknown) (Revision: `HEAD`).  
> **License**: Open-Source | **Timestamp**: `2026-12-25T09:08:25.740Z`  
> **Learning ID**: `LEARN-EVO-apache-maka-learnings`


## Lifecycle Status
- **Current Status**: `QUARANTINED_REJECT`
- **Rejection / Holding Reason**: Rejected fail-closed: MISSING_SOURCE_URI: Knowledge has no source URL or locator; NO_EVIDENCE_RECORDS: Knowledge item has zero associated evidence records
- **Retry Eligibility**: `YES`
- **Candidate Domain**: Domain G

## Original Learning Payload (100% Preserved)
**RULE**:
When building deeply nested asynchronous state machines or recursive future chains in Rust (especially engines handling complex serialization, protocol adaptation, or multi-step reconciliation), you MUST NOT rely on inline `Box::pin(async { ... })`. You MUST wrap the future instantiations inside non-inlined constructors marked with `#[inline(never)]`.

**WHY**:
In Rust's async/await implementation, every `.await` point inside an async block creates a state variant containing all variables held across that await point. When code utilizes inline `Box::pin(async { ... })`, LLVM's aggressive inlining collapses the future generators of outer and inner frames into the caller's stack frame *before* moving the final future structure to the heap. On debug builds (where compiler optimizations and frame packing are disabled) or on platforms with strict thread stack boundaries (such as Windows default 1 MiB or Linux musl 2 MiB thread stacks), deeply nested async functions will blow past stack limits during future initialization, triggering a deterministic stack overflow (`STATUS_STACK_OVERFLOW` / `SIGSEGV`) before the future ever executes its first poll.

**WHEN TO APPLY**:
- Rust runtimes, agent frameworks, or protocol dispatch engines where futures contain large local structures (e.g., prompt buffers, JSON ASTs, crypto keys).
- Any async function where the future size exceeds 16 KiB or nests more than 4 levels deep in sub-pipelines.
- Systems that run native test suites in unoptimized debug modes (`cargo test`).

**VERIFIED IMPLEMENTATION PATTERN**:
```rust
use futures_util::future::BoxFuture;

/// Forces LLVM to allocate the future frame out-of-line on the heap,
/// ensuring the calling stack frame consumes only pointer-width overhead.
#[inline(never)]
pub fn box_future<'a, T, F>(make: impl FnOnce() -> F) -> BoxFuture<'a, T>
where
    F: std::future::Future<Output = T> + Send + 'a,
{
    Box::pin(make())
}

#[inline(never)]
pub fn box_result<'a, T, E, F>(make: impl FnOnce() -> F) -> BoxFuture<'a, Result<T, E>>
where
    F: std::future::Future<Output = Result<T, E>> + Send + 'a,
{
    Box::pin(make())
}

// Usage in recursive/nested engine reconciliation:
pub async fn reconcile_step(&mut self, claim: &Claim) -> Result<(), RunError> {
    // LLVM cannot inline the generator body into the caller's stack frame.
    box_result(|| async move {
        let large_context = self.load_heavy_context(claim).await?;
        self.dispatch_downstream(large_context).await
    })
    .await
}
```

**NEGATIVE CONSTRAINT**:
```rust
// NEVER do this in recursive or deeply nested async state engines:
pub async fn reconcile_step(&mut self, claim: &Claim) -> Result<(), RunError> {
    // ANTI-PATTERN: The compiler can inline the async closure/block.

## Quality Gate Validation Dimensions
```json
{
  "validator_version": "0.1.0",
  "validated_at": "2026-12-25T09:08:25.964Z",
  "decision": "REJECT",
  "decision_reason": "Rejected fail-closed: MISSING_SOURCE_URI: Knowledge has no source URL or locator; NO_EVIDENCE_RECORDS: Knowledge item has zero associated evidence records",
  "recommended_action": "REJECT_FAIL_CLOSED",
  "confidence_score": 0,
  "confidence_justification": "Evaluated across 7 dimensions (Score: 0%). Source=FAIL (UNTRUSTED_EXTERNAL), Evidence=WARN (0 effective sources), Correctness=PASS, Reusability=PASS, Completeness=PASS, Freshness=WARN, Conflict=PASS.",
  "item": {
    "id": "cand-1798189705964",
    "title": "Heap Allocation of Deep Async State Machines via Non-Inlined Constructor Wrappers",
    "category": "ENGINEERING_PATTERN",
    "domain": "ARCHITECTURE",
    "source_id": "apache-maka-learnings",
    "source_uri": "",
    "source_version": "HEAD",
    "content_hash": "399c7cbb09c5acea7967c65e78bacf4eac3ea70fc0bbd72f79a9555730855084"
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
        "Harvested/verified timestamp recorded: 2026-12-25T09:08:25.965Z"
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
  "auth_token": "c4bc6155f8dbda5be4748e3abcac66e7522658532255cf23dfc06647494695a4"
}
```

## Remediation Checklist to Enable Promotion
- [ ] Verify empirical reproducibility on isolated sandbox fixture.
- [ ] Add missing implementation code block or negative constraint.
- [ ] Authorize human signature token if targeting Core laws or Domain M.
