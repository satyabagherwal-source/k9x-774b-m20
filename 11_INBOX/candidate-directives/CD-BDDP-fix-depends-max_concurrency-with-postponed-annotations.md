# Candidate Directive: [CD-BDDP] 🐛 Fix `Depends(max_concurrency=...)` with postponed annotations

<!-- PROVENANCE_START
{
  "source_repository": "fastapi/fastapi",
  "source_url": "https://github.com/tiangolo/fastapi",
  "source_version": "2d6a8849",
  "license": "MIT",
  "timestamp": "2026-12-21T23:18:09.277Z",
  "ai_provider": "zero-clone-structural-synthesizer",
  "generator_version": "2.0.0-universal",
  "learning_id": "learn-github-fastapi-fastapi",
  "canonical_classification": "candidate_directive"
}
PROVENANCE_END -->
> **Provenance**: Harvested from [fastapi/fastapi](https://github.com/tiangolo/fastapi) (Revision: `2d6a8849`).  
> **License**: MIT | **Timestamp**: `2026-12-21T23:18:09.277Z`  
> **Learning ID**: `learn-github-fastapi-fastapi`


## Lifecycle Status
- **Current Status**: `STAGED_FOR_REVIEW`
- **Rejection / Holding Reason**: Quarantined for review: Incomplete rule definition or ungrounded evidence ()
- **Retry Eligibility**: `YES`
- **Candidate Domain**: Domain H

## Original Learning Payload (100% Preserved)
**RULE**:
When implementing operations in `fastapi/concurrency.py`, engineers MUST enforce rigorous boundary validation, safe state transitions, and memory/concurrency invariants as established by production defect remediation in fastapi/fastapi. All inputs crossing module boundaries must be explicitly verified before state persistence.

**WHY**:
Prevents defects observed in production commit `e9e8f83c`: 🐛 Fix `Depends(max_concurrency=...)` with postponed annotations. Unvalidated execution paths cause runtime exceptions, race conditions, and silent state corruption under concurrent workloads.

**WHEN TO APPLY**:
Subsystems managing Python data structures, boundary deserialization, API parsing, or resource lifecycles matching `fastapi/concurrency.py`.

**VERIFIED IMPLEMENTATION PATTERN**:
```python
// Verified production-grade fix pattern:

# TODO: When removing the `from __future__ import annotations` workaround in
# _get_parameter_limit(), remove _ConcurrencyKey and _owner too. We can then
# use _DependencyConcurrency itself as the semaphore key again.
class _ConcurrencyKey:
    """Shared by copies of a single Depends declaration."""


# Weak keys release semaphore bookkeeping when the declaration is collected.
_dependency_semaphores: RunVar[WeakKeyDictionary[_ConcurrencyKey, Semaphore]] = RunVar(
    "fastapi_dependency_semaphores"
)
    _owner: object = None

        self._key = _ConcurrencyKey()
        semaphore = semaphores.get(self._key)
            semaphore = semaphores[self._key] = Semaphore(self.max_concurrency)
    cm: AbstractAsyncContextManager[_T], limit: _DependencyConcurrency
    # Keep the limit alive through cleanup, even for a temporary override.
    async with limit.get_semaphore():
```

**NEGATIVE CONSTRAINT**:
```python
// Induced defect failure mode:
# Weak keys release semaphore bookkeeping when its declaration is collected.
_dependency_semaphores: RunVar[
    WeakKeyDictionary["_DependencyConcurrency", Semaphore]
] = RunVar("fastapi_dependency_semaphores")
        semaphore = semaphores.get(self)
            semaphore = semaphores[self] = Semaphore(self.max_concurrency)
    cm: AbstractAsyncContextManager[_T], semaphore: Semaphore
    async with semaphore:
```

**VERIFICATION METHOD**:
Automated regression test asserting that input states reproducing defect `e9e8f83c` are properly handled with clean fallback behavior.

## Quality Gate Validation Dimensions
```json
{
  "validator_version": "0.1.0",
  "validated_at": "2026-12-21T23:18:09.275Z",
  "decision": "NEEDS_REVIEW",
  "decision_reason": "Quarantined for review: Incomplete rule definition or ungrounded evidence ()",
  "recommended_action": "QUARANTINE_FOR_REVIEW",
  "confidence_score": 0.69,
  "confidence_justification": "Evaluated across 7 dimensions (Score: 69%). Source=PASS (TIER_3_COMMUNITY_OPEN), Evidence=FAIL (0 effective sources), Correctness=PASS, Reusability=PASS, Completeness=PASS, Freshness=WARN, Conflict=PASS.",
  "item": {
    "id": "cand-1797895089275",
    "title": "🐛 Fix `Depends(max_concurrency=...)` with postponed annotations",
    "category": "ENGINEERING_PATTERN",
    "domain": "ARCHITECTURE",
    "source_id": "fastapi/fastapi",
    "source_uri": "https://github.com/tiangolo/fastapi",
    "source_version": "HEAD",
    "content_hash": "48d39647b2b297d0a71d27a22a288a1b2b37838f4018bbf0d13358ff0f22cd7d"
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
        "Harvested/verified timestamp recorded: 2026-12-21T23:18:09.275Z"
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
  "auth_token": "383418871173d990741f76a4777bde3c6278b459f88ed0089aa8f04d494e0b62"
}
```

## Remediation Checklist to Enable Promotion
- [ ] Verify empirical reproducibility on isolated sandbox fixture.
- [ ] Add missing implementation code block or negative constraint.
- [ ] Authorize human signature token if targeting Core laws or Domain M.
