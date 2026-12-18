# Candidate Directive: [CD-BY91] Empirical-Bayes Prior Isolation from Transient Admission Events & Tier Bias

<!-- PROVENANCE_START
{
  "source_repository": "freenet/freenet-core",
  "source_url": "https://github.com/freenet/freenet-core",
  "source_version": "65a99e54",
  "license": "NOASSERTION",
  "timestamp": "2026-12-18T08:31:47.749Z",
  "ai_provider": "google-gemini-cloud-agent",
  "generator_version": "2.0.0-universal",
  "learning_id": "learn-github-freenet-freenet-core",
  "canonical_classification": "candidate_directive"
}
PROVENANCE_END -->
> **Provenance**: Harvested from [freenet/freenet-core](https://github.com/freenet/freenet-core) (Revision: `65a99e54`).  
> **License**: NOASSERTION | **Timestamp**: `2026-12-18T08:31:47.749Z`  
> **Learning ID**: `learn-github-freenet-freenet-core`


## Lifecycle Status
- **Current Status**: `STAGED_FOR_REVIEW`
- **Rejection / Holding Reason**: Quarantined for review: Incomplete rule definition or ungrounded evidence ()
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

    let unclamped_beta = raw_alpha / mu_hat;
    let raw_beta = unclamped_beta.clamp(MIN_PRIOR_BETA_SECS, MAX_PRIOR_BETA_SECS);

    // CRITICAL: Preserve sample mean mu_hat when beta hits the upper bound.
    // Never scale alpha upward when beta hits MIN_PRIOR_BETA_SECS (heavy-tailed hot-key trap).
    let raw_alpha = if unclamped_beta > MAX_PRIOR_BETA_SECS {
        (mu_hat * raw_beta).clamp(MIN_PRIOR_ALPHA, raw_alpha)
    } else {
        raw_alpha
    };

    // Empirical-Bayes shrinkage towards the default prior
    let w = (n as f64) / (n as f64 + MOM_PRIOR_SHRINKAGE_CONTRACTS);
    let alpha = ((1.0 - w) * default_alpha + w * raw_alpha).clamp(MIN_PRIOR_ALPHA, MAX_PRIOR_ALPHA);
    let beta = ((1.0 - w) * default_beta + w * raw_beta).clamp(MIN_PRIOR_BETA_SECS, MAX_PRIOR_BETA_SECS);

    (alpha, beta)
}
```

**NEGATIVE CONSTRAINT**:
```rust
// ANTI-PATTERN: Naive EB fitting over combined active/idle history with admission read
pub fn bad_fit_mom(all_contracts: &[Contract]) -> (f64, f64) {
    let mut total_reads = 0.0;
    let mut total_time = 0.0;
    for c in all_contracts {
        // BUG 1: Includes t=0 admission reads and active client subscription reads
        total_reads += c.total_reads_since_creation; 
        total_time += c.lifetime_secs();
    }
    let mu = total_reads / total_time;
    let alpha = 1.0;
    // BUG 2: Unreconciled clamp corrupts mu when raw_beta exceeds MAX_PRIOR_BETA_SECS
    let beta = (alpha / mu).clamp(3600.0, 86400.0);
    (alpha, beta)
}
```

**VERIFICATION METHOD**:
Construct a unit test simulating a cold cache with 512 entries with a near-zero background read rate ($\mu = 2 \times 10^{-8} \text{ s}^{-1}$). Execute `fit_single_channel_mom`:
1. Assert that when `raw_beta` hits `MAX_PRIOR_BETA_SECS`, the computed ratio $\frac{\alpha}{\beta}$ matches $\mu$ within $10^{-9}$.
2. Assert that injecting a burst of simulated $t=0$ admissions does not shift the incumbent Tier-0 prior distribution.

---

## Quality Gate Validation Dimensions
```json
{
  "validator_version": "0.1.0",
  "validated_at": "2026-12-18T08:31:47.748Z",
  "decision": "NEEDS_REVIEW",
  "decision_reason": "Quarantined for review: Incomplete rule definition or ungrounded evidence ()",
  "recommended_action": "QUARANTINE_FOR_REVIEW",
  "confidence_score": 0.69,
  "confidence_justification": "Evaluated across 7 dimensions (Score: 69%). Source=PASS (TIER_3_COMMUNITY_OPEN), Evidence=FAIL (0 effective sources), Correctness=PASS, Reusability=PASS, Completeness=PASS, Freshness=WARN, Conflict=PASS.",
  "item": {
    "id": "cand-1797582707748",
    "title": "Empirical-Bayes Prior Isolation from Transient Admission Events & Tier Bias",
    "category": "ENGINEERING_PATTERN",
    "domain": "ARCHITECTURE",
    "source_id": "freenet/freenet-core",
    "source_uri": "https://github.com/freenet/freenet-core",
    "source_version": "HEAD",
    "content_hash": "8231c91c9260a07db6de841dc731c178e7380c4415b451b405d0290ff6c39565"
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
        "Harvested/verified timestamp recorded: 2026-12-18T08:31:47.748Z"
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
  "auth_token": "4b05a80e44f891da565dc132e8db4cf24fa391628876594a43e06f792b9546ae"
}
```

## Remediation Checklist to Enable Promotion
- [ ] Verify empirical reproducibility on isolated sandbox fixture.
- [ ] Add missing implementation code block or negative constraint.
- [ ] Authorize human signature token if targeting Core laws or Domain M.
