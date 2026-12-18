# Candidate Directive: [CD-CZLW] Empirical-Bayes Prior Isolation from Transient Admission Events & Tier Bias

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
When computing empirical-Bayes priors (e.g., via Method of Moments over Gamma-Poisson conjugate distributions) to estimate long-term demand rates for cached/hosted objects, the estimator MUST exclude $t=0$ admission read events, restored historical counter bursts, and observations collected while an object was explicitly pinned or subscribed in a higher tier. Furthermore, when clamping prior parameters ($\beta$) to guardrail bounds, the corresponding shape parameter ($\alpha$) MUST be proportionally adjusted to preserve the observed sample mean rate ($\hat{\mu}$).

**WHY**:
Including the admission read event ($t=0$) biases the arrival rate upward by approximately $\frac{1}{\text{mean\_age}}$. On restart or under high admission volume, this causes older un-accessed entries to have their estimated demand fall below the synthetic cold-start prior of incoming candidates. The cache enters a catastrophic churn treadmill: every newly admitted object immediately replaces an incumbent object, only to be replaced itself on the next tick. If $\beta$ (exposure time) is clamped to `MAX_PRIOR_BETA_SECS` without scaling $\alpha$, the computed rate $\hat{\mu} = \frac{\alpha}{\beta}$ is distorted, causing the cache to assign unearned high priority to cold objects and evicting warm ones.

**WHEN TO APPLY**:
Apply to any distributed caching, content routing, or peer-to-peer storage tier where objects transition between active (subscribed/pinned) and idle (Tier-0/candidate) states, and admission decisions depend on Bayesian rate estimation.

**VERIFIED IMPLEMENTATION PATTERN**:
```rust
// crates/core/src/ring/hosting/estimators.rs
pub const MIN_PRIOR_ALPHA: f64 = 0.05;
pub const MAX_PRIOR_ALPHA: f64 = 4.0;
pub const MIN_PRIOR_BETA_SECS: f64 = 24.0 * 3600.0; // 1 day
pub const MAX_PRIOR_BETA_SECS: f64 = 30.0 * 24.0 * 3600.0; // 30 days
pub const MOM_PRIOR_SHRINKAGE_CONTRACTS: f64 = 32.0;

pub fn fit_single_channel_mom(
    obs: &[(f64, f64)], // (decayed_reads, decayed_exposure_secs)
    default_alpha: f64,
    default_beta: f64,
) -> (f64, f64) {
    let mut sum_y = 0.0;
    let mut sum_t = 0.0;
    let mut sum_t2 = 0.0;
    let n = obs.len();

    for &(y, t) in obs {
        sum_y += y;
        sum_t += t;
        sum_t2 += t * t;
    }

    // Invariant: Guard against division-by-zero and near-zero non-informative states
    if sum_t <= 0.0 || sum_t2 <= 0.0 || sum_y <= 1e-12 {
        return (default_alpha, default_beta);
    }

    let mu_hat = sum_y / sum_t;
    let s2 = sum_y / sum_t; // Poisson variance baseline

    // Method of moments overdispersion calculation
    let raw_alpha = if s2 > mu_hat {
        (mu_hat * mu_hat) / (s2 - mu_hat)
    } else {
        default_alpha
    };

## Quality Gate Validation Dimensions
```json
{
  "validator_version": "0.1.0",
  "validated_at": "2026-12-18T08:32:36.163Z",
  "decision": "REJECT",
  "decision_reason": "Rejected fail-closed: MISSING_SOURCE_URI: Knowledge has no source URL or locator; NO_EVIDENCE_RECORDS: Knowledge item has zero associated evidence records",
  "recommended_action": "REJECT_FAIL_CLOSED",
  "confidence_score": 0,
  "confidence_justification": "Evaluated across 7 dimensions (Score: 0%). Source=FAIL (UNTRUSTED_EXTERNAL), Evidence=WARN (0 effective sources), Correctness=PASS, Reusability=PASS, Completeness=PASS, Freshness=WARN, Conflict=PASS.",
  "item": {
    "id": "cand-1797582756163",
    "title": "Empirical-Bayes Prior Isolation from Transient Admission Events & Tier Bias",
    "category": "ENGINEERING_PATTERN",
    "domain": "ARCHITECTURE",
    "source_id": "freenet-freenet-core-learnings",
    "source_uri": "",
    "source_version": "HEAD",
    "content_hash": "67dfd9af36c3b100493828dd1561557c19bb35041f264ad390406c0b821cd6b1"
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
        "Expresses generalized engineering invariants (3 architectural markers)",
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
        "Harvested/verified timestamp recorded: 2026-12-18T08:32:36.163Z"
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
  "auth_token": "b0bc51b3a4d7c3781d9f39af80d65d14d5b645249ca61256e0f4df106fb66947"
}
```

## Remediation Checklist to Enable Promotion
- [ ] Verify empirical reproducibility on isolated sandbox fixture.
- [ ] Add missing implementation code block or negative constraint.
- [ ] Authorize human signature token if targeting Core laws or Domain M.
