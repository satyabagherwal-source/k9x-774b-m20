# Candidate Directive: [CD-I9PW] Fixed-Point Integer Representation for Concurrent Financial Metrics

<!-- PROVENANCE_START
{
  "source_repository": "Kuberwastaken/claurst",
  "source_url": "https://github.com/Kuberwastaken/claurst",
  "source_version": "30f41829",
  "license": "GPL-3.0",
  "timestamp": "2026-12-11T10:02:59.636Z",
  "ai_provider": "google-gemini-cloud-agent",
  "generator_version": "2.0.0-universal",
  "learning_id": "learn-github-kuberwastaken-claurst",
  "canonical_classification": "candidate_directive"
}
PROVENANCE_END -->
> **Provenance**: Harvested from [Kuberwastaken/claurst](https://github.com/Kuberwastaken/claurst) (Revision: `30f41829`).  
> **License**: GPL-3.0 | **Timestamp**: `2026-12-11T10:02:59.636Z`  
> **Learning ID**: `learn-github-kuberwastaken-claurst`


## Lifecycle Status
- **Current Status**: `STAGED_FOR_REVIEW`
- **Rejection / Holding Reason**: Quarantined for review: Incomplete rule definition or ungrounded evidence ()
- **Retry Eligibility**: `YES`
- **Candidate Domain**: Domain J

## Original Learning Payload (100% Preserved)
**RULE**:
Multi-threaded telemetry and cost-tracking structures accumulating financial micro-amounts (such as LLM API token costs) MUST NOT use floating-point primitive types (`f32`, `f64`) in concurrent memory registers. Costs MUST be tracked as discrete integer micro-denominations (e.g., millicents: $10^{-5}\text{ USD}$, or micro-dollars: $10^{-6}\text{ USD}$) stored inside atomic integer containers (`AtomicU64`). Conversions to user-facing floating-point representations MUST occur only at formatting and visualization boundaries.

**WHY**:
Floating-point arithmetic violates associativity due to rounding errors ($ (a + b) + c \neq a + (b + c) $). Furthermore, modern hardware architectures do not support lock-free atomic floating-point addition instructions (like `fetch_add` on `f64`). Concurrently accumulating token costs with floating-point atomics requires either heavy lock contention (mutexes), lossy atomic compare-and-swap (CAS) loops prone to livelock, or silent bit-drift in financial accounting.

**WHEN TO APPLY**:
All systems calculating LLM billing, API invocation fees, rate-limiting tokens, or high-throughput financial transactions across multi-threaded execution contexts.

**VERIFIED IMPLEMENTATION PATTERN**:
```rust
use std::sync::atomic::{AtomicU64, Ordering};
use std::sync::Arc;

/// SessionMetrics maintains zero-lock high-throughput metrics.
/// All monetary values represent integer millicents ($0.00001 USD).
#[derive(Debug, Default)]
pub struct SessionMetrics {
    total_cost_millicents: AtomicU64,
    total_input_tokens: AtomicU64,
    total_output_tokens: AtomicU64,
}

impl SessionMetrics {
    const MILLICENTS_PER_USD: f64 = 100_000.0;

    pub fn new() -> Arc<Self> {
        Arc::new(Self::default())
    }

    /// Add a cost in USD. Converts to discrete integer millicents before atomic fetch_add.
    #[inline]
    pub fn add_cost(&self, usd: f64) {
        if usd <= 0.0 || !usd.is_finite() {
            return;
        }
        let millicents = (usd * Self::MILLICENTS_PER_USD).round() as u64;
        self.total_cost_millicents.fetch_add(millicents, Ordering::Relaxed);
    }

    /// Read the accumulated cost formatted back to USD.
    #[inline]
    pub fn total_cost_usd(&self) -> f64 {
        let millicents = self.total_cost_millicents.load(Ordering::Relaxed);
        millicents as f64 / Self::MILLICENTS_PER_USD
    }

    #[inline]
    pub fn add_tokens(&self, input: u32, output: u32) {
        self.total_input_tokens.fetch_add(input as u64, Ordering::Relaxed);
        self.total_output_tokens.fetch_add(output as u64, Ordering::Relaxed);
    }
}
```

**NEGATIVE CONSTRAINT**:
```rust
// ANTI-PATTERN: Storing float directly, or using Mutex<f64> on high-throughput paths
use std::sync::Mutex;
pub struct BadMetrics {
    // Bottlenecks concurrent threads calling provider APIs
    pub cost: Mutex<f64>,
}
impl BadMetrics {
    pub fn add(&self, val: f64) {
        let mut g = self.cost.lock().unwrap();
        *g += val; // Inherent IEEE-754 rounding creep: 0.1 + 0.2 = 0.30000000000000004
    }
}
```

**VERIFICATION METHOD**:
1. Run property-based tests accumulating 100,000 parallel additions of $0.00001 USD across 16 threads; assert final cost equals exactly $1.00000 USD without float truncation loss.
2. Assert that `std::mem::size_of::<SessionMetrics>()` requires zero mutex overhead.

---

## Quality Gate Validation Dimensions
```json
{
  "validator_version": "0.1.0",
  "validated_at": "2026-12-11T10:02:59.635Z",
  "decision": "NEEDS_REVIEW",
  "decision_reason": "Quarantined for review: Incomplete rule definition or ungrounded evidence ()",
  "recommended_action": "QUARANTINE_FOR_REVIEW",
  "confidence_score": 0.69,
  "confidence_justification": "Evaluated across 7 dimensions (Score: 69%). Source=PASS (TIER_3_COMMUNITY_OPEN), Evidence=FAIL (0 effective sources), Correctness=PASS, Reusability=PASS, Completeness=PASS, Freshness=WARN, Conflict=PASS.",
  "item": {
    "id": "cand-1796983379635",
    "title": "Fixed-Point Integer Representation for Concurrent Financial Metrics",
    "category": "ENGINEERING_PATTERN",
    "domain": "ARCHITECTURE",
    "source_id": "Kuberwastaken/claurst",
    "source_uri": "https://github.com/Kuberwastaken/claurst",
    "source_version": "HEAD",
    "content_hash": "600489309753ccb7f6ffbe5862edfe8f323236b56b1213c6fdad11d8ce018b6c"
  },
  "evidence_fingerprint": "ece9d10e7392fc66",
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
        "Direct empirical evidence ratio: 0% (0/1)",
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
        "Harvested/verified timestamp recorded: 2026-12-11T10:02:59.635Z"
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
    "EVID-UNSPECIFIED"
  ],
  "auth_token": "9d31c9e5b49d7d2a428d6b18636bb3f436361d529a459d00c570046dcea1d5f7"
}
```

## Remediation Checklist to Enable Promotion
- [ ] Verify empirical reproducibility on isolated sandbox fixture.
- [ ] Add missing implementation code block or negative constraint.
- [ ] Authorize human signature token if targeting Core laws or Domain M.
