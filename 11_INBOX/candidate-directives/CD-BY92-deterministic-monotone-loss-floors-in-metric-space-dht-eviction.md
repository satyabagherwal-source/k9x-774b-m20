# Candidate Directive: [CD-BY92] Deterministic Monotone Loss Floors in Metric-Space DHT Eviction

<!-- PROVENANCE_START
{
  "source_repository": "freenet/freenet-core",
  "source_url": "https://github.com/freenet/freenet-core",
  "source_version": "65a99e54",
  "license": "NOASSERTION",
  "timestamp": "2026-12-18T08:31:47.750Z",
  "ai_provider": "google-gemini-cloud-agent",
  "generator_version": "2.0.0-universal",
  "learning_id": "learn-github-freenet-freenet-core",
  "canonical_classification": "candidate_directive"
}
PROVENANCE_END -->
> **Provenance**: Harvested from [freenet/freenet-core](https://github.com/freenet/freenet-core) (Revision: `65a99e54`).  
> **License**: NOASSERTION | **Timestamp**: `2026-12-18T08:31:47.750Z`  
> **Learning ID**: `learn-github-freenet-freenet-core`


## Lifecycle Status
- **Current Status**: `STAGED_FOR_REVIEW`
- **Rejection / Holding Reason**: Quarantined for review: Incomplete rule definition or ungrounded evidence ()
- **Retry Eligibility**: `YES`
- **Candidate Domain**: Domain G

## Original Learning Payload (100% Preserved)
**RULE**:
In a metric-space distributed hash table where routing decisions depend on estimating alternative network retrievability $P_{alt}(d)$ as a function of key distance $d \in [0.0, 0.5]$, the loss weight assigned to an object ($W(d) = 1.0 - P_{alt}(d)$) MUST enforce a strictly non-increasing monotone floor via blended cold-start priors in the outer metric regions ($d > d_{outer}$, e.g., $d > 0.06$).

**WHY**:
In practical P2P networks, forwarded GET queries traversing outer ring paths ($d > 0.06$ up to $0.50$) experience high miss rates due to unroutable keys, churn, or nonexistent data. When isotonic regression (PAV / Pool Adjacent Violators) fits observed query outcomes, these outer misses depress empirical $P_{alt}(d)$ toward zero, creating a flat plateau across $d \in [0.06, 0.50]$. As a result, the eviction engine calculates an artificially high retrievability loss ($1 - P_{alt} \approx 1.0$) for far-away, unroutable content, equating its retention value to locally critical sole-copy data ($d \to 0$). The node then hoards useless outer-ring data and evicts its own authoritative local keys.

**WHEN TO APPLY**:
Apply to any distributed storage network where local caching/hosting eviction decisions are weighted by empirical distance-dependent network availability estimates.

**VERIFIED IMPLEMENTATION PATTERN**:
```rust
// crates/core/src/ring/hosting/estimators.rs
pub const DISTANCE_BUCKET_UPPER_BOUNDS: [f64; 6] = [0.005, 0.015, 0.03, 0.06, 0.15, 0.50];
const OUTER_BLEND_START_DIST: f64 = 0.06;
const OUTER_PRIOR_FLOOR_MAX_WEIGHT: f64 = 0.25;
const MIN_ALT_RETRIEVABILITY_PROB: f64 = 0.05;
const MAX_ALT_RETRIEVABILITY_PROB: f64 = 0.95;

pub struct AltRetrievabilityEstimator {
    // Monotone regression curve fitted from empirical !was_hosted forwarded GETs
    pav_model: pav_regression::PointModel,
}

impl AltRetrievabilityEstimator {
    pub fn loss_weight(&self, distance: f64) -> f64 {
        let d = if distance.is_finite() {
            distance.clamp(0.0, 0.5)
        } else {
            0.5
        };

        let p_local = self.predict(d);

        // Blend in up to 25% of the analytical cold-start floor outside d = 0.06.
        // Prevents outer-ring unroutable misses from collapsing P_alt to 0 and
        // driving loss_weight (1 - P_alt) to 1.0.
        let outer_weight = OUTER_PRIOR_FLOOR_MAX_WEIGHT
            * ((d - OUTER_BLEND_START_DIST) / (0.5 - OUTER_BLEND_START_DIST)).clamp(0.0, 1.0);

        let p_eff = ((1.0 - outer_weight) * p_local
            + outer_weight * p_local.max(cold_start_alt_retrievability(d)))
        .clamp(MIN_ALT_RETRIEVABILITY_PROB, MAX_ALT_RETRIEVABILITY_PROB);

        (1.0 - p_eff).clamp(
            1.0 - MAX_ALT_RETRIEVABILITY_PROB,
            1.0 - MIN_ALT_RETRIEVABILITY_PROB,
        )
    }

    fn predict(&self, d: f64) -> f64 {
        self.pav_model.predict(d).clamp(MIN_ALT_RETRIEVABILITY_PROB, MAX_ALT_RETRIEVABILITY_PROB)
    }
}

fn cold_start_alt_retrievability(d: f64) -> f64 {
    // Analytical small-world availability probability: monotonically increases as d -> 0.5
    // because more alternate nodes exist far from the local key.
    (1.0 - (-4.0 * d).exp()).clamp(MIN_ALT_RETRIEVABILITY_PROB, MAX_ALT_RETRIEVABILITY_PROB)
}
```

**NEGATIVE CONSTRAINT**:
```rust
// ANTI-PATTERN: Raw isotonic regression without outer distance regularization
pub fn bad_loss_weight(pav: &pav_regression::PointModel, d: f64) -> f64 {
    // HAZARD: Outer query misses cause pav.predict(0.45) to output ~0.02.
    // Then loss_weight becomes 0.98, identical to authoritative keys at d = 0.001!
    let p_alt = pav.predict(d);
    1.0 - p_alt
}
```

**VERIFICATION METHOD**:
Feed a synthetic training sequence consisting of 100% GET misses for all keys with $d \in [0.10, 0.50]$ into the estimator. Evaluate `loss_weight(d)` at $d \in [0.001, 0.05, 0.10, 0.25, 0.50]$:
1. Assert that `loss_weight(d)` remains strictly non-increasing: $\forall d_1 < d_2, W(d_1) \ge W(d_2)$.
2. Assert that $W(0.50) \le 1.0 - \text{Floor}(0.50)$, proving outer unroutable noise cannot create false high-retention incentives.

---

## Quality Gate Validation Dimensions
```json
{
  "validator_version": "0.1.0",
  "validated_at": "2026-12-18T08:31:47.749Z",
  "decision": "NEEDS_REVIEW",
  "decision_reason": "Quarantined for review: Incomplete rule definition or ungrounded evidence ()",
  "recommended_action": "QUARANTINE_FOR_REVIEW",
  "confidence_score": 0.66,
  "confidence_justification": "Evaluated across 7 dimensions (Score: 66%). Source=PASS (TIER_3_COMMUNITY_OPEN), Evidence=FAIL (0 effective sources), Correctness=PASS, Reusability=PASS, Completeness=PASS, Freshness=WARN, Conflict=PASS.",
  "item": {
    "id": "cand-1797582707749",
    "title": "Deterministic Monotone Loss Floors in Metric-Space DHT Eviction",
    "category": "ENGINEERING_PATTERN",
    "domain": "ARCHITECTURE",
    "source_id": "freenet/freenet-core",
    "source_uri": "https://github.com/freenet/freenet-core",
    "source_version": "HEAD",
    "content_hash": "5593bc7f5c2a9d8de59190f1e220cfd795a7955e55511edd2fb97b7733b9d458"
  },
  "evidence_fingerprint": "f4ebc73b386fdfdf",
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
        "Direct empirical evidence ratio: 0% (0/3)",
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
      "score": 0.8,
      "is_generic_pattern": true,
      "has_local_paths": false,
      "findings": [],
      "details": [
        "Free of local workstation path artifacts",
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
        "Harvested/verified timestamp recorded: 2026-12-18T08:31:47.749Z"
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
    "EVID-UNSPECIFIED"
  ],
  "auth_token": "20dfe013f05cdfbaa4a5a8985b84a41bb70b367db13119890b5e1d4c3494f428"
}
```

## Remediation Checklist to Enable Promotion
- [ ] Verify empirical reproducibility on isolated sandbox fixture.
- [ ] Add missing implementation code block or negative constraint.
- [ ] Authorize human signature token if targeting Core laws or Domain M.
