# Candidate Directive: [CD-T4V7] Cryptographic Anchor Jitter for Distributed Polling

<!-- PROVENANCE_START
{
  "source_repository": "3441293738-creatorhub-learnings",
  "source_url": "unknown",
  "source_version": "HEAD",
  "license": "Open-Source",
  "timestamp": "2026-12-11T08:19:27.931Z",
  "ai_provider": "universal-multi-artifact-distributor",
  "generator_version": "2.0.0-universal",
  "learning_id": "LEARN-EVO-3441293738-creatorhub-learnings",
  "canonical_classification": "candidate_directive"
}
PROVENANCE_END -->
> **Provenance**: Harvested from [3441293738-creatorhub-learnings](unknown) (Revision: `HEAD`).  
> **License**: Open-Source | **Timestamp**: `2026-12-11T08:19:27.931Z`  
> **Learning ID**: `LEARN-EVO-3441293738-creatorhub-learnings`


## Lifecycle Status
- **Current Status**: `QUARANTINED_REJECT`
- **Rejection / Holding Reason**: Rejected fail-closed: MISSING_SOURCE_URI: Knowledge has no source URL or locator; NO_EVIDENCE_RECORDS: Knowledge item has zero associated evidence records
- **Retry Eligibility**: `YES`
- **Candidate Domain**: Domain G

## Original Learning Payload (100% Preserved)
**RULE**:
Periodic background poll intervals **MUST** compute delays using an immutable pseudo-random seed derived cryptographically from task identity and anchor timestamps (`SHA-256(key + created_at + last_at)`). Schedulers **MUST NOT** use non-deterministic runtime random generators (`random.uniform()`) inside recurring scheduler evaluation loops.

**WHY**:
Dynamic, unseeded random jitter recalculates on every polling pass or daemon restart. When a process restarts or an event loop evaluates a queue every 1,000ms, a non-persisted random jitter calculation continuously rolls new execution horizons. This causes "execution clustering" (stampeding herds on external APIs when multiple tasks re-roll short delays simultaneously) or "starvation drift" (work is delayed indefinitely if restarted before high random margins elapse). Deterministic seed derivation guarantees that interval deadlines remain completely stable across system restarts while distributing queue workload evenly across time.

**WHEN TO APPLY**:
Use in all job engines, cron loops, social network scrapers, rate-limit retriers, and monitoring workers that poll external REST endpoints with rate quotas.

**VERIFIED IMPLEMENTATION PATTERN**:
```python
# Sourced from app/engine/cadence.py
import hashlib
import math
from datetime import datetime, timedelta

def bounded_ratio(value: float) -> float:
    ratio = float(value)
    return min(1.0, max(0.0, ratio)) if math.isfinite(ratio) else 0.0

def periodic_deadline(
    last_at: datetime | None,
    interval_seconds: float,
    *,
    key: str,
    jitter: float,
    created_at: datetime | None = None,
    first_spread_seconds: float = 0
) -> datetime | None:
    anchor = last_at or created_at
    if anchor is None:
        return None

    # Cryptographically stable anchor based on task coordinates
    seed = f"{key}|{created_at.isoformat() if created_at else ''}|{anchor.isoformat()}"
    fraction = int.from_bytes(hashlib.sha256(seed.encode("utf-8")).digest()[:8], "big") / 2**64

    if last_at is None:
        delay = max(0.0, float(first_spread_seconds)) * fraction
    else:
        base = max(0.0, float(interval_seconds))
        delay = base * (1.0 + bounded_ratio(jitter) * fraction)

    return anchor + timedelta(seconds=delay)
```

**NEGATIVE CONSTRAINT**:
```python
# ANTI-PATTERN: Non-deterministic jitter rolls new random intervals on every tick

## Quality Gate Validation Dimensions
```json
{
  "validator_version": "0.1.0",
  "validated_at": "2026-12-11T08:19:28.099Z",
  "decision": "REJECT",
  "decision_reason": "Rejected fail-closed: MISSING_SOURCE_URI: Knowledge has no source URL or locator; NO_EVIDENCE_RECORDS: Knowledge item has zero associated evidence records",
  "recommended_action": "REJECT_FAIL_CLOSED",
  "confidence_score": 0,
  "confidence_justification": "Evaluated across 7 dimensions (Score: 0%). Source=FAIL (UNTRUSTED_EXTERNAL), Evidence=WARN (0 effective sources), Correctness=PASS, Reusability=PASS, Completeness=PASS, Freshness=WARN, Conflict=PASS.",
  "item": {
    "id": "cand-1796977168099",
    "title": "Cryptographic Anchor Jitter for Distributed Polling",
    "category": "ENGINEERING_PATTERN",
    "domain": "ARCHITECTURE",
    "source_id": "3441293738-creatorhub-learnings",
    "source_uri": "",
    "source_version": "HEAD",
    "content_hash": "028d4731275291103338a2664adc2d016e55a5a746282ae04b080e6a1dfc3a17"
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
        "Harvested/verified timestamp recorded: 2026-12-11T08:19:28.099Z"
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
  "auth_token": "37726a367ee916721a53aa477572149ed023b97850d0827ba82c5d9ebc59813b"
}
```

## Remediation Checklist to Enable Promotion
- [ ] Verify empirical reproducibility on isolated sandbox fixture.
- [ ] Add missing implementation code block or negative constraint.
- [ ] Authorize human signature token if targeting Core laws or Domain M.
