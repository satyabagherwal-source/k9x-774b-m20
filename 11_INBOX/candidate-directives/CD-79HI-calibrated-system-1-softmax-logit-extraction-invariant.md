# Candidate Directive: [CD-79HI] Calibrated System 1 Softmax Logit Extraction Invariant

<!-- PROVENANCE_START
{
  "source_repository": "hf-autotrust-jev-27b-vl-learnings",
  "source_url": "unknown",
  "source_version": "HEAD",
  "license": "Open-Source",
  "timestamp": "2026-12-11T08:02:27.479Z",
  "ai_provider": "universal-multi-artifact-distributor",
  "generator_version": "2.0.0-universal",
  "learning_id": "LEARN-EVO-hf-autotrust-jev-27b-vl-learnings",
  "canonical_classification": "candidate_directive"
}
PROVENANCE_END -->
> **Provenance**: Harvested from [hf-autotrust-jev-27b-vl-learnings](unknown) (Revision: `HEAD`).  
> **License**: Open-Source | **Timestamp**: `2026-12-11T08:02:27.479Z`  
> **Learning ID**: `LEARN-EVO-hf-autotrust-jev-27b-vl-learnings`


## Lifecycle Status
- **Current Status**: `QUARANTINED_REJECT`
- **Rejection / Holding Reason**: Rejected fail-closed: MISSING_SOURCE_URI: Knowledge has no source URL or locator; NO_EVIDENCE_RECORDS: Knowledge item has zero associated evidence records
- **Retry Eligibility**: `YES`
- **Candidate Domain**: Domain K

## Original Learning Payload (100% Preserved)
**RULE**:
When operating the multimodal model as a System 1 Decision Classifier (e.g., document ranking or ranking search results), the score MUST be computed directly from the normalized log-probabilities of predefined target class tokens at the decision index position in a single forward pass. The system MUST NOT invoke generative decoding (`model.generate()`) for single-pass decision tasks.

**WHY**:
Running autoregressive generation to extract a discrete decision or rank score introduces $O(K \times \text{layers})$ sequential forward passes, sampling variance, temperature decay distortion, and non-deterministic text parsing overhead. System 1 decisions must be exact, calibrated, deterministic, and executed in a single forward evaluation ($O(1)$ decoding steps) in under 500ms.

**WHEN TO APPLY**:
Recommendation ranking pipelines, search re-ranking modules, zero-shot triage classifiers, and robot affordance confidence gating.

**VERIFIED IMPLEMENTATION PATTERN**:
```python
import torch
import torch.nn.functional as F
from typing import Dict, List

class SystemOneDecisionExtractor:
    """
    Extracts calibrated probabilities directly from target logit indexes in a single pass.
    Zero autoregressive loop overhead; guaranteed deterministic System 1 latency.
    """
    def __init__(self, model: torch.nn.Module, candidate_token_map: Dict[str, int]):
        self.model = model
        self.candidate_token_map = candidate_token_map
        self.candidate_ids = list(candidate_token_map.values())
        self.candidate_keys = list(candidate_token_map.keys())

    @torch.inference_mode()
    def compute_decision_probabilities(
        self, 
        input_ids: torch.Tensor, 
        attention_mask: torch.Tensor,
        decision_token_pos: int = -1
    ) -> Dict[str, float]:
        """
        Executes single forward pass and computes normalized softmax over target decision space.
        """
        outputs = self.model(
            input_ids=input_ids,
            attention_mask=attention_mask,
            use_cache=False,
            return_dict=True
        )
        # Extract logits at the designated decision index (default: final prompt token)
        # Shape: [batch_size, vocab_size]
        decision_logits = outputs.logits[:, decision_token_pos, :]
        
        # Isolate candidate logits
        target_logits = decision_logits[:, self.candidate_ids] # [batch, len(candidates)]

## Quality Gate Validation Dimensions
```json
{
  "validator_version": "0.1.0",
  "validated_at": "2026-12-11T08:02:27.653Z",
  "decision": "REJECT",
  "decision_reason": "Rejected fail-closed: MISSING_SOURCE_URI: Knowledge has no source URL or locator; NO_EVIDENCE_RECORDS: Knowledge item has zero associated evidence records",
  "recommended_action": "REJECT_FAIL_CLOSED",
  "confidence_score": 0,
  "confidence_justification": "Evaluated across 7 dimensions (Score: 0%). Source=FAIL (UNTRUSTED_EXTERNAL), Evidence=WARN (0 effective sources), Correctness=PASS, Reusability=PASS, Completeness=PASS, Freshness=WARN, Conflict=PASS.",
  "item": {
    "id": "cand-1796976147653",
    "title": "Calibrated System 1 Softmax Logit Extraction Invariant",
    "category": "ENGINEERING_PATTERN",
    "domain": "ARCHITECTURE",
    "source_id": "hf-autotrust-jev-27b-vl-learnings",
    "source_uri": "",
    "source_version": "HEAD",
    "content_hash": "9c0af51f6df90a418d5e3c77de1c162b62edae9293f2d08ce44c47530699935a"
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
        "Harvested/verified timestamp recorded: 2026-12-11T08:02:27.653Z"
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
  "auth_token": "00cf4631a6ca70dcb7884134cbe3d8c750ed73a37d91bef0bc597b622a389d76"
}
```

## Remediation Checklist to Enable Promotion
- [ ] Verify empirical reproducibility on isolated sandbox fixture.
- [ ] Add missing implementation code block or negative constraint.
- [ ] Authorize human signature token if targeting Core laws or Domain M.
