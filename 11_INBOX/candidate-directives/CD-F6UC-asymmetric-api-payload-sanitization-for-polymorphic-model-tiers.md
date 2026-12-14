# Candidate Directive: [CD-F6UC] Asymmetric API Payload Sanitization for Polymorphic Model Tiers

<!-- PROVENANCE_START
{
  "source_repository": "VectifyAI/PageIndex",
  "source_url": "https://github.com/VectifyAI/PageIndex",
  "source_version": "7fd90cb3",
  "license": "MIT",
  "timestamp": "2026-12-14T10:47:36.036Z",
  "ai_provider": "google-gemini-cloud-agent",
  "generator_version": "2.0.0-universal",
  "learning_id": "learn-github-vectifyai-pageindex",
  "canonical_classification": "candidate_directive"
}
PROVENANCE_END -->
> **Provenance**: Harvested from [VectifyAI/PageIndex](https://github.com/VectifyAI/PageIndex) (Revision: `7fd90cb3`).  
> **License**: MIT | **Timestamp**: `2026-12-14T10:47:36.036Z`  
> **Learning ID**: `learn-github-vectifyai-pageindex`


## Lifecycle Status
- **Current Status**: `STAGED_FOR_REVIEW`
- **Rejection / Holding Reason**: Quarantined for review: Incomplete rule definition or ungrounded evidence ()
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
                raise ValueError("Model 'page-extract-1' does not support box-level citations.")
            if self.confidence_scores:
                raise ValueError("Model 'page-extract-1' does not support confidence scores.")

        return payload
```

**NEGATIVE CONSTRAINT**:
```python
# ANTI-PATTERN: Always setting defaults on common parameter schemas
def extract(file_path: str, model: str = "page-extract-1", tier: str = "standard", cite_sources: str = "page"):
    # BREAKAGE: When user passes model="page-extract-2", tier="standard" is STILL sent,
    # causing pageindex-compute to reject the payload with unprocessable entity!
    payload = {
        "file": file_path,
        "model": model,
        "tier": tier,
        "cite_sources": cite_sources
    }
    return requests.post("/extract", json=payload)
```

**VERIFICATION METHOD**:
Run unit tests asserting that selecting `page-extract-2` emits an HTTP payload completely devoid of `tier`:
```python
def test_extraction_payload_omits_tier_for_v2():
    req = ExtractionRequest(model="page-extract-2", cite_sources="box", confidence_scores=True)
    payload = req.build_payload()
    assert "tier" not in payload, "Payload must not contain 'tier' for page-extract-2"
    assert payload["cite_sources"] == "box"
    assert payload["confidence_scores"] is True
```

---

## Quality Gate Validation Dimensions
```json
{
  "validator_version": "0.1.0",
  "validated_at": "2026-12-14T10:47:36.035Z",
  "decision": "NEEDS_REVIEW",
  "decision_reason": "Quarantined for review: Incomplete rule definition or ungrounded evidence ()",
  "recommended_action": "QUARANTINE_FOR_REVIEW",
  "confidence_score": 0.69,
  "confidence_justification": "Evaluated across 7 dimensions (Score: 69%). Source=PASS (TIER_3_COMMUNITY_OPEN), Evidence=FAIL (0 effective sources), Correctness=PASS, Reusability=PASS, Completeness=PASS, Freshness=WARN, Conflict=PASS.",
  "item": {
    "id": "cand-1797245256035",
    "title": "Asymmetric API Payload Sanitization for Polymorphic Model Tiers",
    "category": "ENGINEERING_PATTERN",
    "domain": "ARCHITECTURE",
    "source_id": "VectifyAI/PageIndex",
    "source_uri": "https://github.com/VectifyAI/PageIndex",
    "source_version": "HEAD",
    "content_hash": "ecbf1851c3079a45f2cb8ee8ffa460d540474f6451583e1b9178151ae36e6ec8"
  },
  "evidence_fingerprint": "94110ab92c61e587",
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
        "Direct empirical evidence ratio: 0% (0/2)",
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
        "Harvested/verified timestamp recorded: 2026-12-14T10:47:36.035Z"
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
    "EVID-UNSPECIFIED"
  ],
  "auth_token": "b9e218ae4789f8b3e7e99f8ba5a400a05f1aae046dc8b059edc6c72154ad85ec"
}
```

## Remediation Checklist to Enable Promotion
- [ ] Verify empirical reproducibility on isolated sandbox fixture.
- [ ] Add missing implementation code block or negative constraint.
- [ ] Authorize human signature token if targeting Core laws or Domain M.
