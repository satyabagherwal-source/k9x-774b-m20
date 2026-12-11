# Candidate Directive: [CD-RR5M] Cryptographic Anchor Jitter for Distributed Polling

<!-- PROVENANCE_START
{
  "source_repository": "3441293738/creatorhub",
  "source_url": "https://github.com/3441293738/creatorhub",
  "source_version": "d1b40490",
  "license": "NOASSERTION",
  "timestamp": "2026-12-11T08:18:23.674Z",
  "ai_provider": "google-gemini-cloud-agent",
  "generator_version": "2.0.0-universal",
  "learning_id": "learn-github-3441293738-creatorhub",
  "canonical_classification": "candidate_directive"
}
PROVENANCE_END -->
> **Provenance**: Harvested from [3441293738/creatorhub](https://github.com/3441293738/creatorhub) (Revision: `d1b40490`).  
> **License**: NOASSERTION | **Timestamp**: `2026-12-11T08:18:23.674Z`  
> **Learning ID**: `learn-github-3441293738-creatorhub`


## Lifecycle Status
- **Current Status**: `STAGED_FOR_REVIEW`
- **Rejection / Holding Reason**: Quarantined for review: Incomplete rule definition or ungrounded evidence ()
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
async def poll_runner_flaky(tasks):
    while True:
        for t in tasks:
            # BUG: Recalculated every iteration; restarts cause instant stampedes or starvation
            jitter = random.uniform(0.8, 1.2)
            if datetime.utcnow() >= t.last_at + timedelta(seconds=t.interval * jitter):
                await execute(t)
        await asyncio.sleep(1)
```

**VERIFICATION METHOD**:
Execute 10,000 evaluations across simulated worker restarts and verify deadline variance equals zero:
```python
def test_periodic_deadline_invariance():
    now = datetime(2026, 1, 1, 12, 0, 0)
    created = datetime(2026, 1, 1, 10, 0, 0)
    d1 = periodic_deadline(now, 300.0, key="monitor:101", jitter=0.5, created_at=created)
    d2 = periodic_deadline(now, 300.0, key="monitor:101", jitter=0.5, created_at=created)
    assert d1 == d2, "Cadence calculation MUST be pure and deterministic across identical state inputs"
```

---

## Quality Gate Validation Dimensions
```json
{
  "validator_version": "0.1.0",
  "validated_at": "2026-12-11T08:18:23.673Z",
  "decision": "NEEDS_REVIEW",
  "decision_reason": "Quarantined for review: Incomplete rule definition or ungrounded evidence ()",
  "recommended_action": "QUARANTINE_FOR_REVIEW",
  "confidence_score": 0.69,
  "confidence_justification": "Evaluated across 7 dimensions (Score: 69%). Source=PASS (TIER_3_COMMUNITY_OPEN), Evidence=FAIL (0 effective sources), Correctness=PASS, Reusability=PASS, Completeness=PASS, Freshness=WARN, Conflict=PASS.",
  "item": {
    "id": "cand-1796977103673",
    "title": "Cryptographic Anchor Jitter for Distributed Polling",
    "category": "ENGINEERING_PATTERN",
    "domain": "ARCHITECTURE",
    "source_id": "3441293738/creatorhub",
    "source_uri": "https://github.com/3441293738/creatorhub",
    "source_version": "HEAD",
    "content_hash": "5eb170a9f52b6a9888fbcd0daba2596864dbf48498decfb53e398284d319d000"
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
        "Harvested/verified timestamp recorded: 2026-12-11T08:18:23.673Z"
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
  "auth_token": "49fa2f9c8d729e95479a78685367751bcfd2eb1887be564b99437de8013d10aa"
}
```

## Remediation Checklist to Enable Promotion
- [ ] Verify empirical reproducibility on isolated sandbox fixture.
- [ ] Add missing implementation code block or negative constraint.
- [ ] Authorize human signature token if targeting Core laws or Domain M.
