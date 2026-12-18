# Candidate Directive: [CD-CZLW] Deterministic Monotone Loss Floors in Metric-Space DHT Eviction

<!-- PROVENANCE_START
{
  "source_repository": "freenet-freenet-core-learnings",
  "source_url": "unknown",
  "source_version": "HEAD",
  "license": "Open-Source",
  "timestamp": "2026-12-18T08:32:35.965Z",
  "ai_provider": "universal-multi-artifact-distributor",
  "generator_version": "2.0.0-universal",
  "learning_id": "LEARN-EVO-freenet-freenet-core-learnings",
  "canonical_classification": "candidate_directive"
}
PROVENANCE_END -->
> **Provenance**: Harvested from [freenet-freenet-core-learnings](unknown) (Revision: `HEAD`).  
> **License**: Open-Source | **Timestamp**: `2026-12-18T08:32:35.965Z`  
> **Learning ID**: `LEARN-EVO-freenet-freenet-core-learnings`


## Lifecycle Status
- **Current Status**: `QUARANTINED_REJECT`
- **Rejection / Holding Reason**: Rejected fail-closed: MISSING_SOURCE_URI: Knowledge has no source URL or locator; NO_EVIDENCE_RECORDS: Knowledge item has zero associated evidence records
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

## Quality Gate Validation Dimensions
```json
{
  "validator_version": "0.1.0",
  "validated_at": "2026-12-18T08:32:36.164Z",
  "decision": "REJECT",
  "decision_reason": "Rejected fail-closed: MISSING_SOURCE_URI: Knowledge has no source URL or locator; NO_EVIDENCE_RECORDS: Knowledge item has zero associated evidence records",
  "recommended_action": "REJECT_FAIL_CLOSED",
  "confidence_score": 0,
  "confidence_justification": "Evaluated across 7 dimensions (Score: 0%). Source=FAIL (UNTRUSTED_EXTERNAL), Evidence=WARN (0 effective sources), Correctness=PASS, Reusability=PASS, Completeness=PASS, Freshness=WARN, Conflict=PASS.",
  "item": {
    "id": "cand-1797582756164",
    "title": "Deterministic Monotone Loss Floors in Metric-Space DHT Eviction",
    "category": "ENGINEERING_PATTERN",
    "domain": "ARCHITECTURE",
    "source_id": "freenet-freenet-core-learnings",
    "source_uri": "",
    "source_version": "HEAD",
    "content_hash": "28c90a05ca7062cda6f5506781aac552d6dea1ce03a515b41e10ebae61ce6eec"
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
        "Harvested/verified timestamp recorded: 2026-12-18T08:32:36.164Z"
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
  "auth_token": "2894fb479bbe2784dc86a21669de9152ed47d168801d83a39bfeb3e705c67044"
}
```

## Remediation Checklist to Enable Promotion
- [ ] Verify empirical reproducibility on isolated sandbox fixture.
- [ ] Add missing implementation code block or negative constraint.
- [ ] Authorize human signature token if targeting Core laws or Domain M.
