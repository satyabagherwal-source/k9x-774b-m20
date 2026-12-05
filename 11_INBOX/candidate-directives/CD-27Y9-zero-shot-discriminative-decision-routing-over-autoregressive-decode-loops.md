# Candidate Directive: [CD-27Y9] Zero-Shot Discriminative Decision Routing Over Autoregressive Decode Loops

<!-- PROVENANCE_START
{
  "source_repository": "hf-fastino-gliner2.5-decide-learnings",
  "source_url": "unknown",
  "source_version": "HEAD",
  "license": "Open-Source",
  "timestamp": "2026-12-05T09:40:29.337Z",
  "ai_provider": "universal-multi-artifact-distributor",
  "generator_version": "2.0.0-universal",
  "learning_id": "LEARN-EVO-hf-fastino-gliner2.5-decide-learnings",
  "canonical_classification": "candidate_directive"
}
PROVENANCE_END -->
> **Provenance**: Harvested from [hf-fastino-gliner2.5-decide-learnings](unknown) (Revision: `HEAD`).  
> **License**: Open-Source | **Timestamp**: `2026-12-05T09:40:29.337Z`  
> **Learning ID**: `LEARN-EVO-hf-fastino-gliner2.5-decide-learnings`


## Lifecycle Status
- **Current Status**: `QUARANTINED_REJECT`
- **Rejection / Holding Reason**: Rejected fail-closed: MISSING_SOURCE_URI: Knowledge has no source URL or locator; NO_EVIDENCE_RECORDS: Knowledge item has zero associated evidence records
- **Retry Eligibility**: `YES`
- **Candidate Domain**: Domain H

## Original Learning Payload (100% Preserved)
**RULE**:
Systems executing closed-set or dynamic-candidate routing, intent triage, or operational classification MUST utilize single-forward-pass bidirectional span/discriminative encoders rather than autoregressive text-generation LLMs. Operational routing MUST NOT depend on autoregressive decode loops or string-parsing schemas (JSON/regex extraction from generative streams).

**WHY**:
Autoregressive decode loops suffer from:
- $O(K)$ token latency where each token requires an individual memory-bandwidth-bound inference step.
- Hallucination risks where generated strings diverge from candidate schemas.
- High memory footprint from accumulating KV caches for multiple requests.
A discriminative cross-encoder with dynamic label injection achieves sub-10ms latency, deterministic schema constraints, and lower computational cost per routing decision.

**WHEN TO APPLY**:
Apply to any agent control plane, API gateway, customer support router, moderation firewall, or workflow dispatcher where the output belongs to a predefined or dynamically computed set of candidate actions, tags, or intents.

**VERIFIED IMPLEMENTATION PATTERN**:
```python
import torch
import torch.nn.functional as F
from typing import List, Dict, Union

class DiscriminativeDecisionRouter:
    """
    Production-grade single-pass dynamic schema router.
    Executes zero-shot routing without autoregressive generation.
    """
    def __init__(self, model, tokenizer, device: str = "cuda"):
        self.model = model.to(device).eval()
        self.tokenizer = tokenizer
        self.device = device
        # Invariant: Reserved separator tokens must be mapped to specific token IDs
        self.struct_sep = "[SEP_STRUCT]"
        self.text_sep = "[SEP_TEXT]"
        self.prefix_token = "[P]"

    @torch.inference_mode()
    def route_decision(
        self,
        text: str,
        candidates: List[str],
        multi_label: bool = False,
        threshold: float = 0.5
    ) -> Dict[str, Union[str, List[str], Dict[str, float]]]:
        if not candidates:
            raise ValueError("Candidate set must contain at least one valid routing label.")
        if not text.strip():
            raise ValueError("Input text cannot be empty or whitespace.")

        # Construct single-sequence dynamic representation
        # Format: [P] Label1 [P] Label2 ... [SEP_STRUCT] [SEP_TEXT] Text
        schema_segment = "".join([f"{self.prefix_token} {c} " for c in candidates])

## Quality Gate Validation Dimensions
```json
{
  "validator_version": "0.1.0",
  "validated_at": "2026-12-05T09:40:29.502Z",
  "decision": "REJECT",
  "decision_reason": "Rejected fail-closed: MISSING_SOURCE_URI: Knowledge has no source URL or locator; NO_EVIDENCE_RECORDS: Knowledge item has zero associated evidence records",
  "recommended_action": "REJECT_FAIL_CLOSED",
  "confidence_score": 0,
  "confidence_justification": "Evaluated across 7 dimensions (Score: 0%). Source=FAIL (UNTRUSTED_EXTERNAL), Evidence=WARN (0 effective sources), Correctness=PASS, Reusability=PASS, Completeness=PASS, Freshness=WARN, Conflict=PASS.",
  "item": {
    "id": "cand-1796463629501",
    "title": "Zero-Shot Discriminative Decision Routing Over Autoregressive Decode Loops",
    "category": "ENGINEERING_PATTERN",
    "domain": "ARCHITECTURE",
    "source_id": "hf-fastino-gliner2.5-decide-learnings",
    "source_uri": "",
    "source_version": "HEAD",
    "content_hash": "aa79ac42a7bfb4791fc7b8c5fbcae1841b19d6ce17de8d89286b5e945cf240a0"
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
        "Harvested/verified timestamp recorded: 2026-12-05T09:40:29.502Z"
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
  "auth_token": "a7c77547ca3ea1b04dfb5c7a7c54c1bb17be218913cd87ba95f78a0c3992ba11"
}
```

## Remediation Checklist to Enable Promotion
- [ ] Verify empirical reproducibility on isolated sandbox fixture.
- [ ] Add missing implementation code block or negative constraint.
- [ ] Authorize human signature token if targeting Core laws or Domain M.
