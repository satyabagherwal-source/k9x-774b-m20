# Candidate Directive: [CD-GS09] Asymmetric API Payload Sanitization for Polymorphic Model Tiers

<!-- PROVENANCE_START
{
  "source_repository": "vectifyai-pageindex-learnings",
  "source_url": "unknown",
  "source_version": "HEAD",
  "license": "Open-Source",
  "timestamp": "2026-12-14T10:48:49.958Z",
  "ai_provider": "universal-multi-artifact-distributor",
  "generator_version": "2.0.0-universal",
  "learning_id": "LEARN-EVO-vectifyai-pageindex-learnings",
  "canonical_classification": "candidate_directive"
}
PROVENANCE_END -->
> **Provenance**: Harvested from [vectifyai-pageindex-learnings](unknown) (Revision: `HEAD`).  
> **License**: Open-Source | **Timestamp**: `2026-12-14T10:48:49.958Z`  
> **Learning ID**: `LEARN-EVO-vectifyai-pageindex-learnings`


## Lifecycle Status
- **Current Status**: `QUARANTINED_REJECT`
- **Rejection / Holding Reason**: Rejected fail-closed: MISSING_SOURCE_URI: Knowledge has no source URL or locator; NO_EVIDENCE_RECORDS: Knowledge item has zero associated evidence records
- **Retry Eligibility**: `YES`
- **Candidate Domain**: Domain H

## Original Learning Payload (100% Preserved)
**RULE**:
When an SDK client interacts with backend compute APIs that exhibit asymmetric parameter support across different model versions or tiers (e.g., Version 1 requires fixed execution tiers; Version 2 eliminates tiers and requires bounding box coordinates), client request payload builders **MUST NOT** assign default values for parameters that are invalid or deprecated in other versions. Parameters **MUST** be emitted conditionally based on explicit invocation or strict capability validation.

**WHY**:
Setting default values (e.g., `tier: "standard"`) on generic wrapper methods introduces forward-incompatibility traps. When the backend deploys a new compute engine (e.g., `page-extract-2`) that strictly validates incoming request bodies and refuses deprecated or unsupported parameters (e.g., refusing `tier` when running tier-less extractors), the client fails with 400 Bad Request errors despite the user having written seemingly valid code.

**WHEN TO APPLY**:
Apply in API client adapters, SDK wrappers, and RPC serializing layers where underlying microservices support multiple versions of a model or algorithm with diverging parameter schemas.

**VERIFIED IMPLEMENTATION PATTERN**:
```python
from typing import Optional, Dict, Any

class ExtractionRequest:
    def __init__(
        self,
        model: Optional[str] = None,
        tier: Optional[str] = None,
        cite_sources: Optional[str] = None,
        confidence_scores: bool = False
    ):
        self.model = model or "page-extract-1"
        self.tier = tier
        self.cite_sources = cite_sources
        self.confidence_scores = confidence_scores

    def build_payload(self) -> Dict[str, Any]:
        payload: Dict[str, Any] = {}
        
        # Invariant: model and tier only sent when explicitly given or validated
        if self.model:
            payload["model"] = self.model

        # Capability enforcement: page-extract-2 has no tiers; page-extract-1 rejects "box"
        if self.model == "page-extract-2":
            if self.tier is not None:
                raise ValueError("Model 'page-extract-2' does not support 'tier'.")
            if self.cite_sources is not None:
                payload["cite_sources"] = self.cite_sources
            if self.confidence_scores:
                payload["confidence_scores"] = True
        else:
            # Legacy page-extract-1 defaults
            if self.tier is not None:
                payload["tier"] = self.tier
            elif self.model == "page-extract-1":
                payload["tier"] = "standard"  # Safe default only for legacy
                
            if self.cite_sources == "box":

## Quality Gate Validation Dimensions
```json
{
  "validator_version": "0.1.0",
  "validated_at": "2026-12-14T10:48:50.121Z",
  "decision": "REJECT",
  "decision_reason": "Rejected fail-closed: MISSING_SOURCE_URI: Knowledge has no source URL or locator; NO_EVIDENCE_RECORDS: Knowledge item has zero associated evidence records",
  "recommended_action": "REJECT_FAIL_CLOSED",
  "confidence_score": 0,
  "confidence_justification": "Evaluated across 7 dimensions (Score: 0%). Source=FAIL (UNTRUSTED_EXTERNAL), Evidence=WARN (0 effective sources), Correctness=PASS, Reusability=PASS, Completeness=PASS, Freshness=WARN, Conflict=PASS.",
  "item": {
    "id": "cand-1797245330121",
    "title": "Asymmetric API Payload Sanitization for Polymorphic Model Tiers",
    "category": "ENGINEERING_PATTERN",
    "domain": "ARCHITECTURE",
    "source_id": "vectifyai-pageindex-learnings",
    "source_uri": "",
    "source_version": "HEAD",
    "content_hash": "e19f8a68e57d9e883e13a2e49ea8c572da43304ebdd54c9d47a9ad82d93f540c"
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
        "Harvested/verified timestamp recorded: 2026-12-14T10:48:50.121Z"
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
  "auth_token": "b494afa70a71ed4be967ee082ee652a734889946bc487a6053d13dc8adc9c6ac"
}
```

## Remediation Checklist to Enable Promotion
- [ ] Verify empirical reproducibility on isolated sandbox fixture.
- [ ] Add missing implementation code block or negative constraint.
- [ ] Authorize human signature token if targeting Core laws or Domain M.
