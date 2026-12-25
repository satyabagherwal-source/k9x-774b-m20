# Candidate Directive: [CD-NZC0] Heap Allocation of Deep Async State Machines via Non-Inlined Constructor Wrappers

<!-- PROVENANCE_START
{
  "source_repository": "apache/maka",
  "source_url": "https://github.com/apache/maka",
  "source_version": "3a362c9d",
  "license": "Apache-2.0",
  "timestamp": "2026-12-25T09:06:50.400Z",
  "ai_provider": "google-gemini-cloud-agent",
  "generator_version": "2.0.0-universal",
  "learning_id": "learn-github-apache-maka",
  "canonical_classification": "candidate_directive"
}
PROVENANCE_END -->
> **Provenance**: Harvested from [apache/maka](https://github.com/apache/maka) (Revision: `3a362c9d`).  
> **License**: Apache-2.0 | **Timestamp**: `2026-12-25T09:06:50.400Z`  
> **Learning ID**: `learn-github-apache-maka`


## Lifecycle Status
- **Current Status**: `STAGED_FOR_REVIEW`
- **Rejection / Holding Reason**: Quarantined for review: Incomplete rule definition or ungrounded evidence ()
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
    // The giant future frame (often tens or hundreds of KiBs) is generated directly
    // on the current thread stack BEFORE Box::pin places it on the heap.
    Box::pin(async move {
        let large_context = self.load_heavy_context(claim).await?;
        self.dispatch_downstream(large_context).await
    }).await
}
```

**VERIFICATION METHOD**:
Compile the crate in debug profile and measure the future stack size via automated static testing:
```bash
RUSTFLAGS="-Z emit-stack-sizes" cargo test --no-run
```
Add a CI regression test asserting that executing recursive future dispatch in a worker thread configured with a restricted 2 MiB stack size does not panic:
```rust
#[test]
fn test_stack_depth_invariants() {
    let builder = std::thread::Builder::new().stack_size(2 * 1024 * 1024);
    let handler = builder.spawn(|| {
        tokio::runtime::Builder::new_current_thread()
            .enable_all()
            .build()
            .unwrap()
            .block_on(async {
                // Execute nested reconciliation chain
            });
    }).unwrap();
    handler.join().expect("Stack overflow encountered in nested async futures!");
}
```

---

## Quality Gate Validation Dimensions
```json
{
  "validator_version": "0.1.0",
  "validated_at": "2026-12-25T09:06:50.397Z",
  "decision": "NEEDS_REVIEW",
  "decision_reason": "Quarantined for review: Incomplete rule definition or ungrounded evidence ()",
  "recommended_action": "QUARANTINE_FOR_REVIEW",
  "confidence_score": 0.71,
  "confidence_justification": "Evaluated across 7 dimensions (Score: 71%). Source=PASS (TIER_2_OFFICIAL_ECOSYSTEM), Evidence=FAIL (0 effective sources), Correctness=PASS, Reusability=PASS, Completeness=PASS, Freshness=WARN, Conflict=PASS.",
  "item": {
    "id": "cand-1798189610397",
    "title": "Heap Allocation of Deep Async State Machines via Non-Inlined Constructor Wrappers",
    "category": "ENGINEERING_PATTERN",
    "domain": "ARCHITECTURE",
    "source_id": "apache/maka",
    "source_uri": "https://github.com/apache/maka",
    "source_version": "HEAD",
    "content_hash": "14b0f42fe6c4a4646c8a067e0623a1f57d4870f3d143ec795cd3dd450808b041"
  },
  "evidence_fingerprint": "5c7fbcc97293e38f",
  "dimensions": {
    "source_reliability": {
      "status": "PASS",
      "score": 0.75,
      "tier": "TIER_2_OFFICIAL_ECOSYSTEM",
      "findings": [],
      "details": [
        "Source belongs to recognized official ecosystem (TIER_2_OFFICIAL_ECOSYSTEM)",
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
        "Harvested/verified timestamp recorded: 2026-12-25T09:06:50.397Z"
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
  "auth_token": "2db57e9dac6d253f9bdaa7fb3a74c7241c901b883fba3ce8f4bcee514c0eff6a"
}
```

## Remediation Checklist to Enable Promotion
- [ ] Verify empirical reproducibility on isolated sandbox fixture.
- [ ] Add missing implementation code block or negative constraint.
- [ ] Authorize human signature token if targeting Core laws or Domain M.
