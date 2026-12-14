# Candidate Directive: [CD-0KOO] Zero-Token Categorical Routing Invariant

<!-- PROVENANCE_START
{
  "source_repository": "hf-phocinae-phocinae-largha-150m-v1-learnings",
  "source_url": "unknown",
  "source_version": "HEAD",
  "license": "Open-Source",
  "timestamp": "2026-12-14T08:44:15.474Z",
  "ai_provider": "universal-multi-artifact-distributor",
  "generator_version": "2.0.0-universal",
  "learning_id": "LEARN-EVO-hf-phocinae-phocinae-largha-150m-v1-learnings",
  "canonical_classification": "candidate_directive"
}
PROVENANCE_END -->
> **Provenance**: Harvested from [hf-phocinae-phocinae-largha-150m-v1-learnings](unknown) (Revision: `HEAD`).  
> **License**: Open-Source | **Timestamp**: `2026-12-14T08:44:15.474Z`  
> **Learning ID**: `LEARN-EVO-hf-phocinae-phocinae-largha-150m-v1-learnings`


## Lifecycle Status
- **Current Status**: `QUARANTINED_REJECT`
- **Rejection / Holding Reason**: Rejected fail-closed: MISSING_SOURCE_URI: Knowledge has no source URL or locator; NO_EVIDENCE_RECORDS: Knowledge item has zero associated evidence records
- **Retry Eligibility**: `YES`
- **Candidate Domain**: Domain K

## Original Learning Payload (100% Preserved)
**RULE**:
When implementing deterministic decision engines, safety guardrails, or state routing for AI agents, engineering teams MUST utilize zero-output-token encoder classification or pooled discriminative representations rather than autoregressive decoding loops. Autoregressive token generation for discrete classification MUST NOT be used in the agent critical path.

**WHY**:
Autoregressive generation incurs $O(N)$ memory reads of the entire KV-cache for $N$ generated tokens, vulnerable to decoding drift, option-order bias (recency bias), non-deterministic output tokens, formatting hallucinations, and microtask event-loop blocking. An encoder-based decision head computes the full probability distribution in exactly ONE forward execution pass ($O(1)$ decoding passes), guaranteeing strict type bounds, option-order invariance via symmetric pooling, and provable latencies ($<25\text{ms}$).

**WHEN TO APPLY**:
Apply to all agent safety gating, content moderation filters, tool selection classification, workflow branching, and decision-tree node evaluations where candidate options are known or bounded.

**VERIFIED IMPLEMENTATION PATTERN**:
```python
import torch
import torch.nn as nn
import torch.nn.functional as F

class CalibratedDecisionEngine(nn.Module):
    """
    Zero-token forward execution decision engine.
    Computes calibrated decision distributions in a single forward pass.
    """
    def __init__(self, encoder: nn.Module, hidden_size: int, num_decisions: int):
        super().__init__()
        self.encoder = encoder
        self.decision_head = nn.Linear(hidden_size, num_decisions, bias=False)
        # Temperature parameter for post-hoc calibration
        self.temperature = nn.Parameter(torch.ones(1))

    def forward(
        self, 
        input_ids: torch.Tensor, 
        attention_mask: torch.Tensor
    ) -> dict[str, torch.Tensor]:
        # Single forward pass through modern bidirectional encoder
        outputs = self.encoder(input_ids=input_ids, attention_mask=attention_mask)
        last_hidden_state = outputs.last_hidden_state  # [B, S, D]

        # Mean pooling over unmasked tokens to eliminate positional bias
        input_mask_expanded = attention_mask.unsqueeze(-1).expand(last_hidden_state.size()).float()
        sum_embeddings = torch.sum(last_hidden_state * input_mask_expanded, dim=1)
        sum_mask = torch.clamp(input_mask_expanded.sum(dim=1), min=1e-9)
        pooled = sum_embeddings / sum_mask  # [B, D]

        # Raw logits with zero output tokens emitted
        logits = self.decision_head(pooled)
        
        # Calibrated softmax distribution
        calibrated_logits = logits / torch.clamp(self.temperature, min=1e-3)
        probabilities = F.softmax(calibrated_logits, dim=-1)

## Quality Gate Validation Dimensions
```json
{
  "validator_version": "0.1.0",
  "validated_at": "2026-12-14T08:44:15.667Z",
  "decision": "REJECT",
  "decision_reason": "Rejected fail-closed: MISSING_SOURCE_URI: Knowledge has no source URL or locator; NO_EVIDENCE_RECORDS: Knowledge item has zero associated evidence records",
  "recommended_action": "REJECT_FAIL_CLOSED",
  "confidence_score": 0,
  "confidence_justification": "Evaluated across 7 dimensions (Score: 0%). Source=FAIL (UNTRUSTED_EXTERNAL), Evidence=WARN (0 effective sources), Correctness=PASS, Reusability=PASS, Completeness=PASS, Freshness=WARN, Conflict=PASS.",
  "item": {
    "id": "cand-1797237855667",
    "title": "Zero-Token Categorical Routing Invariant",
    "category": "ENGINEERING_PATTERN",
    "domain": "ARCHITECTURE",
    "source_id": "hf-phocinae-phocinae-largha-150m-v1-learnings",
    "source_uri": "",
    "source_version": "HEAD",
    "content_hash": "210d120ffb09feab58714ef2895c2651259898b1367f05c12c83141a8f9d2b3a"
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
        "Harvested/verified timestamp recorded: 2026-12-14T08:44:15.668Z"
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
  "auth_token": "8aa873c8b10eb64df073718ae02f09f77f4a533df6ec26cd04bf48aeb32e5286"
}
```

## Remediation Checklist to Enable Promotion
- [ ] Verify empirical reproducibility on isolated sandbox fixture.
- [ ] Add missing implementation code block or negative constraint.
- [ ] Authorize human signature token if targeting Core laws or Domain M.
