# Candidate Directive: [CD-RZ2Q] isolate foreground timing and distinguish cancelled connections

<!-- PROVENANCE_START
{
  "source_repository": "Ontos-AI/knowhere",
  "source_url": "https://github.com/Ontos-AI/knowhere",
  "source_version": "c808745d",
  "license": "Apache-2.0",
  "timestamp": "2026-12-31T10:15:57.266Z",
  "ai_provider": "zero-clone-structural-synthesizer",
  "generator_version": "2.0.0-universal",
  "learning_id": "learn-github-ontos-ai-knowhere",
  "canonical_classification": "candidate_directive"
}
PROVENANCE_END -->
> **Provenance**: Harvested from [Ontos-AI/knowhere](https://github.com/Ontos-AI/knowhere) (Revision: `c808745d`).  
> **License**: Apache-2.0 | **Timestamp**: `2026-12-31T10:15:57.266Z`  
> **Learning ID**: `learn-github-ontos-ai-knowhere`


## Lifecycle Status
- **Current Status**: `STAGED_FOR_REVIEW`
- **Rejection / Holding Reason**: Quarantined for review: Incomplete rule definition or ungrounded evidence ()
- **Retry Eligibility**: `YES`
- **Candidate Domain**: Domain H

## Original Learning Payload (100% Preserved)
**RULE**:
When implementing operations in `apps/api/tests/contract/test_retrieval_timing.py`, engineers MUST enforce rigorous boundary validation, safe state transitions, and memory/concurrency invariants as established by production defect remediation in Ontos-AI/knowhere. All inputs crossing module boundaries must be explicitly verified before state persistence.

**WHY**:
Prevents defects observed in production commit `752fb8fe`: api): isolate foreground timing and distinguish cancelled connections. Unvalidated execution paths cause runtime exceptions, race conditions, and silent state corruption under concurrent workloads.

**WHEN TO APPLY**:
Subsystems managing Python data structures, boundary deserialization, API parsing, or resource lifecycles matching `apps/api/tests/contract/test_retrieval_timing.py`.

**VERIFIED IMPLEMENTATION PATTERN**:
```python
// Verified production-grade fix pattern:
from collections.abc import AsyncIterator, Iterator
import pytest_asyncio
from sqlalchemy import text
from sqlalchemy.ext.asyncio import AsyncEngine
@pytest_asyncio.fixture
async def engine(
    monkeypatch: pytest.MonkeyPatch, postgresql_proc: PostgreSQLProcess
) -> AsyncIterator[AsyncEngine]:
    try:
        yield engine
    finally:
        await engine.dispose()

@pytest.mark.asyncio
async def test_connection_creation_reuse_and_contention(
    engine: AsyncEngine, records: list[dict]
) -> None:
    await request(query)
    await request(query)
    async with engine.connect():
        waiting = asyncio.create_task(request(query))
        await asyncio.sleep(0.06)
        assert not waiting.done()
    await asyncio.wait_for(waiting, timeout=3)
    cold, warm, contended = records
    assert cold["connect_count"] == 1 and cold["connect_ms"] > 0
    assert cold["reuse_count"] == cold["connect_failed_count"] == 0
    assert warm["reuse_count"] == contended["reuse_count"] == 1
    assert cold["pool_wait_count"] == warm["pool_wait_count"] == 0
    assert warm["connect_count"] == contended["connect_count"] == 0
    assert warm["checkout_count"] == 1 and warm["sql_ms"] > 0
    assert wa
```

**NEGATIVE CONSTRAINT**:
```python
// Induced defect failure mode:
from collections.abc import Iterator
@pytest.mark.asyncio
async def test_connection_creation_reuse_and_contention(
    monkeypatch: pytest.MonkeyPatch, records: list[dict], postgresql_proc: PostgreSQLProcess
) -> None:
    from sqlalchemy import text
    try:
        await request(query)
        await request(query)
        async with engine.connect():
            waiting = asyncio.create_task(request(query))
            await asyncio.sleep(0.06)
            assert not waiting.done()
        await asyncio.wait_for(waiting, timeout=3)
        cold, warm, contended = records
        assert cold["connect_count"] == 1 and cold["connect_ms"] > 0
        assert cold["pool_wait_count"] == warm["pool_wait_count"] == 0
        assert warm["connect_count"] == contended["connect_count"] == 0
        assert warm["checkout_count"] == 1 and warm["sql_ms"] > 0
        assert warm["stages"]["outside_stages"]["sql_max_ms"] > 0
        assert contended["pool_wait_count"] == 1 and contended["pool_wait_ms"] >= 40
            cancelled = asyncio.create_task(request(query))
            await asyncio.sleep(0.03)
            cancelled.cancel()
            with pytest.raises(asyncio.CancelledError):
      
```

**VERIFICATION METHOD**:
Automated regression test asserting that input states reproducing defect `752fb8fe` are properly handled with clean fallback behavior.

## Quality Gate Validation Dimensions
```json
{
  "validator_version": "0.1.0",
  "validated_at": "2026-12-31T10:15:57.264Z",
  "decision": "NEEDS_REVIEW",
  "decision_reason": "Quarantined for review: Incomplete rule definition or ungrounded evidence ()",
  "recommended_action": "QUARANTINE_FOR_REVIEW",
  "confidence_score": 0.69,
  "confidence_justification": "Evaluated across 7 dimensions (Score: 69%). Source=PASS (TIER_3_COMMUNITY_OPEN), Evidence=FAIL (0 effective sources), Correctness=PASS, Reusability=PASS, Completeness=PASS, Freshness=WARN, Conflict=PASS.",
  "item": {
    "id": "cand-1798712157264",
    "title": "isolate foreground timing and distinguish cancelled connections",
    "category": "ENGINEERING_PATTERN",
    "domain": "ARCHITECTURE",
    "source_id": "Ontos-AI/knowhere",
    "source_uri": "https://github.com/Ontos-AI/knowhere",
    "source_version": "HEAD",
    "content_hash": "3f301edf78e5c451adf4fad5fbaf04843ec847c4802e5a3a1247d451b3863b27"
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
        "Harvested/verified timestamp recorded: 2026-12-31T10:15:57.264Z"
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
  "auth_token": "92719b09282de2154cb867083798f20f6c68c586088b36135faf59f6753261dd"
}
```

## Remediation Checklist to Enable Promotion
- [ ] Verify empirical reproducibility on isolated sandbox fixture.
- [ ] Add missing implementation code block or negative constraint.
- [ ] Authorize human signature token if targeting Core laws or Domain M.
