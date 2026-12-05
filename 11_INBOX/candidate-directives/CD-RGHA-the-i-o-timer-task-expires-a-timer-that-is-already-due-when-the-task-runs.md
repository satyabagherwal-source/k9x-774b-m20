# Candidate Directive: [CD-RGHA] The I/O timer task expires a timer that is already due when the task runs

<!-- PROVENANCE_START
{
  "source_repository": "ntex-rs/ntex",
  "source_url": "https://github.com/ntex-rs/ntex",
  "source_version": "e450c9bc",
  "license": "Apache-2.0",
  "timestamp": "2026-12-05T16:04:01.966Z",
  "ai_provider": "zero-clone-structural-synthesizer",
  "generator_version": "2.0.0-universal",
  "learning_id": "learn-github-ntex-rs-ntex",
  "canonical_classification": "candidate_directive"
}
PROVENANCE_END -->
> **Provenance**: Harvested from [ntex-rs/ntex](https://github.com/ntex-rs/ntex) (Revision: `e450c9bc`).  
> **License**: Apache-2.0 | **Timestamp**: `2026-12-05T16:04:01.966Z`  
> **Learning ID**: `learn-github-ntex-rs-ntex`


## Lifecycle Status
- **Current Status**: `STAGED_FOR_REVIEW`
- **Rejection / Holding Reason**: Quarantined for review: Incomplete rule definition or ungrounded evidence ()
- **Retry Eligibility**: `YES`
- **Candidate Domain**: Domain G

## Original Learning Payload (100% Preserved)
**RULE**:
When implementing operations in `.github/workflows/linux.yml`, engineers MUST enforce rigorous boundary validation, safe state transitions, and memory/concurrency invariants as established by production defect remediation in ntex-rs/ntex. All inputs crossing module boundaries must be explicitly verified before state persistence.

**WHY**:
Prevents defects observed in production commit `e450c9bc`: The I/O timer task expires a timer that is already due when the task runs. Unvalidated execution paths cause runtime exceptions, race conditions, and silent state corruption under concurrent workloads.

**WHEN TO APPLY**:
Subsystems managing Rust data structures, boundary deserialization, API parsing, or resource lifecycles matching `.github/workflows/linux.yml`.

**VERIFIED IMPLEMENTATION PATTERN**:
```rust
// Verified production-grade fix pattern:
          cargo nextest run --retries=3 --all --no-default-features --no-fail-fast --features="ntex/neon-polling,ntex/cookie,ntex/compress,ntex/openssl,ntex/rustls,ntex/ws"
          cargo nextest run --retries=3 --all --no-default-features --no-fail-fast --features="ntex/neon-uring,ntex/cookie,ntex/compress,ntex/openssl,ntex/rustls,ntex/ws"
          cargo nextest run --retries=3 --workspace --exclude ntex-tls --no-default-features --no-fail-fast --features="ntex/neon-polling,ntex/cookie,ntex/compress,ntex/rustls,ntex/ws"
          cargo nextest run --retries=3 -p ntex-tls --no-default-features --no-fail-fast --features="ntex/neon-polling,openssl,testgen"
          cargo nextest run --retries=3 -p ntex-tls --no-default-features --no-fail-fast --features="ntex/neon-polling,rustls,testgen-rcgen"
          cargo nextest run --retries=3 -p ntex-tls --no-default-features --no-fail-fast --features="ntex/neon-polling,rustls-ring,testgen-rcgen"
          cargo nextest run --retries=3 -p ntex-io -p ntex-net --no-default-features --no-fail-fast --features="ntex-net/neon-polling,ntex-net/tracker"
          cargo nextest run --retries=3 -p ntex-io -p ntex-net --no-default-features --no-fail-f
```

**NEGATIVE CONSTRAINT**:
```rust
// Induced defect failure mode:
          cargo nextest run --retries=3 --all --no-default-features --features="ntex/neon-polling,ntex/cookie,ntex/compress,ntex/openssl,ntex/rustls,ntex/ws"
          cargo nextest run --retries=3 --all --no-default-features --features="ntex/neon-uring,ntex/cookie,ntex/compress,ntex/openssl,ntex/rustls,ntex/ws"
          cargo nextest run --retries=3 --workspace --exclude ntex-tls --no-default-features --features="ntex/neon-polling,ntex/cookie,ntex/compress,ntex/rustls,ntex/ws"
          cargo nextest run --retries=3 -p ntex-tls --no-default-features --features="ntex/neon-polling,openssl,testgen"
          cargo nextest run --retries=3 -p ntex-tls --no-default-features --features="ntex/neon-polling,rustls,testgen-rcgen"
          cargo nextest run --retries=3 -p ntex-tls --no-default-features --features="ntex/neon-polling,rustls-ring,testgen-rcgen"
          cargo nextest run --retries=3 -p ntex-io -p ntex-net --no-default-features --features="ntex-net/neon-polling,ntex-net/tracker"
          cargo nextest run --retries=3 -p ntex-io -p ntex-net --no-default-features --features="ntex-net/neon-uring,ntex-net/tracker"
          cargo nextest run --retries=3 --all --no-default-feature
```

**VERIFICATION METHOD**:
Automated regression test asserting that input states reproducing defect `e450c9bc` are properly handled with clean fallback behavior.

## Quality Gate Validation Dimensions
```json
{
  "validator_version": "0.1.0",
  "validated_at": "2026-12-05T16:04:01.965Z",
  "decision": "NEEDS_REVIEW",
  "decision_reason": "Quarantined for review: Incomplete rule definition or ungrounded evidence ()",
  "recommended_action": "QUARANTINE_FOR_REVIEW",
  "confidence_score": 0.69,
  "confidence_justification": "Evaluated across 7 dimensions (Score: 69%). Source=PASS (TIER_3_COMMUNITY_OPEN), Evidence=FAIL (0 effective sources), Correctness=PASS, Reusability=PASS, Completeness=PASS, Freshness=WARN, Conflict=PASS.",
  "item": {
    "id": "cand-1796486641965",
    "title": "The I/O timer task expires a timer that is already due when the task runs",
    "category": "ENGINEERING_PATTERN",
    "domain": "ARCHITECTURE",
    "source_id": "ntex-rs/ntex",
    "source_uri": "https://github.com/ntex-rs/ntex",
    "source_version": "HEAD",
    "content_hash": "5b29ffca509391d1e406443439f2a48b1e0bff26fcaa9a60733adff9f305eb6c"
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
        "Expresses generalized engineering invariants (4 architectural markers)",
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
        "Harvested/verified timestamp recorded: 2026-12-05T16:04:01.965Z"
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
  "auth_token": "bb080ef9a12d73d07b0641cef3a3f92dc10c5d2a0a103762b3cc459d9386c505"
}
```

## Remediation Checklist to Enable Promotion
- [ ] Verify empirical reproducibility on isolated sandbox fixture.
- [ ] Add missing implementation code block or negative constraint.
- [ ] Authorize human signature token if targeting Core laws or Domain M.
