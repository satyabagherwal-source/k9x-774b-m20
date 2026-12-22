# Candidate Directive: [CD-6OA4] External Capability Degraded State Settle Invariant

<!-- PROVENANCE_START
{
  "source_repository": "Ontos-AI/knowhere",
  "source_url": "https://github.com/Ontos-AI/knowhere",
  "source_version": "323e132d",
  "license": "Apache-2.0",
  "timestamp": "2026-12-22T08:06:22.828Z",
  "ai_provider": "google-gemini-cloud-agent",
  "generator_version": "2.0.0-universal",
  "learning_id": "learn-github-ontos-ai-knowhere",
  "canonical_classification": "candidate_directive"
}
PROVENANCE_END -->
> **Provenance**: Harvested from [Ontos-AI/knowhere](https://github.com/Ontos-AI/knowhere) (Revision: `323e132d`).  
> **License**: Apache-2.0 | **Timestamp**: `2026-12-22T08:06:22.828Z`  
> **Learning ID**: `learn-github-ontos-ai-knowhere`


## Lifecycle Status
- **Current Status**: `STAGED_FOR_REVIEW`
- **Rejection / Holding Reason**: Quarantined for review: Incomplete rule definition or ungrounded evidence ()
- **Retry Eligibility**: `YES`
- **Candidate Domain**: Domain G

## Original Learning Payload (100% Preserved)
**RULE**:
Background enrichment loops that process non-critical multi-modal assets (e.g., visual page embeddings, VLM captions, image vectors) MUST evaluate external provider capability availability prior to enqueuing repair jobs. When a downstream provider is unconfigured, disabled, or non-functional, the orchestration stage MUST immediately settle remaining dependencies to `complete` with empty pending sets (`[]`), rather than retaining dependencies in a `pending` state or retrying.

**WHY**:
Retaining unserviceable tasks in `pending` creates infinite repair loops, locks progressive state-machines out of their final promotion stages, and leads to hung pipeline jobs. Without an active API key or with feature flags toggled off, no future retry can succeed. Marking unresolvable stages as `failed` breaks the contract for baseline text availability; retaining them as `pending` leaves callers reading text while the outline and final packages remain invisible forever.

**WHEN TO APPLY**:
Apply in multi-stage asynchronous processing pipelines (e.g., document ingestion, media transcoding, progressive indexing) where baseline features are operational but optional enrichment features rely on third-party API credentials, hardware accelerators (GPUs), or dynamic feature flags.

**VERIFIED IMPLEMENTATION PATTERN**:
```python
from collections.abc import Mapping
from typing import Any, Final

class EnhancementStage(dict):
    status: str
    pending_pages: list[int]
    error: str | None

def settle_vector_repair(
    stage: Mapping[str, Any],
    *,
    remaining_pages: list[int],
    capabilities_available: bool,
) -> dict[str, Any]:
    """
    Settles stage completion deterministically based on operational capability.
    Guarantees pipeline terminates cleanly when external providers are absent.
    """
    # Invariant: If capabilities cannot be provisioned, pending set is forced to empty
    pending_pages: list[int] = remaining_pages if capabilities_available else []
    
    settled: dict[str, Any] = {**stage, "pending_pages": pending_pages}
    
    if not pending_pages:
        settled["status"] = "complete"
        settled["error"] = None
    elif settled.get("status") == "complete":
        # Regression guard: If previously marked complete but has remaining work under active capabilities
        settled["status"] = "pending"
        
    return settled
```

**NEGATIVE CONSTRAINT**:
```python
# ANTI-PATTERN: Blindly assigning remaining work without validating credentials or configuration.
# If visual_retrieval is disabled or API key is absent, pending_pages will never clear.
def unsafe_settle_stage(stage: dict, remaining_pages: list[int]) -> dict:
    stage["pending_pages"] = remaining_pages
    if not remaining_pages:
        stage["status"] = "complete"
    else:
        # BUG: Infinite loop! Background worker retries indefinitely, 
        # document never reaches terminal 'complete' state.
        stage["status"] = "pending"
    return stage
```

**VERIFICATION METHOD**:
Parameterized unit contract verifying state transition across provider configuration states:
```python
import pytest

@pytest.mark.parametrize(
    ("available", "remaining", "expected_status", "expected_pending"),
    [
        (True, [1, 2], "pending", [1, 2]),
        (True, [], "complete", []),
        (False, [1, 2], "complete", []),  # Must drop pending pages immediately
        (False, [], "complete", []),
    ],
)
def test_stage_settlement_provider_invariants(
    available: bool,
    remaining: list[int],
    expected_status: str,
    expected_pending: list[int],
) -> None:
    result = settle_vector_repair(
        {"status": "pending", "error": "previous_err"},
        remaining_pages=remaining,
        capabilities_available=available,
    )
    assert result["status"] == expected_status
    assert result["pending_pages"] == expected_pending
    if not expected_pending:
        assert result["error"] is None
```

---

## Quality Gate Validation Dimensions
```json
{
  "validator_version": "0.1.0",
  "validated_at": "2026-12-22T08:06:22.826Z",
  "decision": "NEEDS_REVIEW",
  "decision_reason": "Quarantined for review: Incomplete rule definition or ungrounded evidence ()",
  "recommended_action": "QUARANTINE_FOR_REVIEW",
  "confidence_score": 0.69,
  "confidence_justification": "Evaluated across 7 dimensions (Score: 69%). Source=PASS (TIER_3_COMMUNITY_OPEN), Evidence=FAIL (0 effective sources), Correctness=PASS, Reusability=PASS, Completeness=PASS, Freshness=WARN, Conflict=PASS.",
  "item": {
    "id": "cand-1797926782826",
    "title": "External Capability Degraded State Settle Invariant",
    "category": "ENGINEERING_PATTERN",
    "domain": "ARCHITECTURE",
    "source_id": "Ontos-AI/knowhere",
    "source_uri": "https://github.com/Ontos-AI/knowhere",
    "source_version": "HEAD",
    "content_hash": "833c69ca0688ae151dc20b56ed56d97cb3b4ee41de8da835669cca2c7b410f93"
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
        "Harvested/verified timestamp recorded: 2026-12-22T08:06:22.826Z"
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
  "auth_token": "922bf0eca5c6ca4ced251351b63922eddbb296a5727f9d6fa406b773c1ced02d"
}
```

## Remediation Checklist to Enable Promotion
- [ ] Verify empirical reproducibility on isolated sandbox fixture.
- [ ] Add missing implementation code block or negative constraint.
- [ ] Authorize human signature token if targeting Core laws or Domain M.
