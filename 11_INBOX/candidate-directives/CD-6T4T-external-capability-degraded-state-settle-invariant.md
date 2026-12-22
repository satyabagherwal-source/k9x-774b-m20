# Candidate Directive: [CD-6T4T] External Capability Degraded State Settle Invariant

<!-- PROVENANCE_START
{
  "source_repository": "ontos-ai-knowhere-learnings",
  "source_url": "unknown",
  "source_version": "HEAD",
  "license": "Open-Source",
  "timestamp": "2026-12-22T08:06:28.974Z",
  "ai_provider": "universal-multi-artifact-distributor",
  "generator_version": "2.0.0-universal",
  "learning_id": "LEARN-EVO-ontos-ai-knowhere-learnings",
  "canonical_classification": "candidate_directive"
}
PROVENANCE_END -->
> **Provenance**: Harvested from [ontos-ai-knowhere-learnings](unknown) (Revision: `HEAD`).  
> **License**: Open-Source | **Timestamp**: `2026-12-22T08:06:28.974Z`  
> **Learning ID**: `LEARN-EVO-ontos-ai-knowhere-learnings`


## Lifecycle Status
- **Current Status**: `QUARANTINED_REJECT`
- **Rejection / Holding Reason**: Rejected fail-closed: MISSING_SOURCE_URI: Knowledge has no source URL or locator; NO_EVIDENCE_RECORDS: Knowledge item has zero associated evidence records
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

## Quality Gate Validation Dimensions
```json
{
  "validator_version": "0.1.0",
  "validated_at": "2026-12-22T08:06:29.114Z",
  "decision": "REJECT",
  "decision_reason": "Rejected fail-closed: MISSING_SOURCE_URI: Knowledge has no source URL or locator; NO_EVIDENCE_RECORDS: Knowledge item has zero associated evidence records",
  "recommended_action": "REJECT_FAIL_CLOSED",
  "confidence_score": 0,
  "confidence_justification": "Evaluated across 7 dimensions (Score: 0%). Source=FAIL (UNTRUSTED_EXTERNAL), Evidence=WARN (0 effective sources), Correctness=PASS, Reusability=PASS, Completeness=PASS, Freshness=WARN, Conflict=PASS.",
  "item": {
    "id": "cand-1797926789113",
    "title": "External Capability Degraded State Settle Invariant",
    "category": "ENGINEERING_PATTERN",
    "domain": "ARCHITECTURE",
    "source_id": "ontos-ai-knowhere-learnings",
    "source_uri": "",
    "source_version": "HEAD",
    "content_hash": "3a3cc0f78ad8fb320c8bca8730422d449d88f33aa9f6fe4ba18c0368a71d75c2"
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
        "Harvested/verified timestamp recorded: 2026-12-22T08:06:29.114Z"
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
  "auth_token": "082c9d2b6a83c2ecf5954d8e912ab1d771944997f7ff7cc7b72ba0313c512d14"
}
```

## Remediation Checklist to Enable Promotion
- [ ] Verify empirical reproducibility on isolated sandbox fixture.
- [ ] Add missing implementation code block or negative constraint.
- [ ] Authorize human signature token if targeting Core laws or Domain M.
