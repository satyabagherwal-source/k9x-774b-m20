# Candidate Directive: [CD-6BSQ] Single-Pass Logit Extraction Invariant (Zero-Token Decision Routing)

<!-- PROVENANCE_START
{
  "source_repository": "hf-liquidai-d1-3b-learnings",
  "source_url": "unknown",
  "source_version": "HEAD",
  "license": "Open-Source",
  "timestamp": "2026-12-12T11:33:21.137Z",
  "ai_provider": "universal-multi-artifact-distributor",
  "generator_version": "2.0.0-universal",
  "learning_id": "LEARN-EVO-hf-liquidai-d1-3b-learnings",
  "canonical_classification": "candidate_directive"
}
PROVENANCE_END -->
> **Provenance**: Harvested from [hf-liquidai-d1-3b-learnings](unknown) (Revision: `HEAD`).  
> **License**: Open-Source | **Timestamp**: `2026-12-12T11:33:21.137Z`  
> **Learning ID**: `LEARN-EVO-hf-liquidai-d1-3b-learnings`


## Lifecycle Status
- **Current Status**: `QUARANTINED_REJECT`
- **Rejection / Holding Reason**: Rejected fail-closed: MISSING_SOURCE_URI: Knowledge has no source URL or locator; NO_EVIDENCE_RECORDS: Knowledge item has zero associated evidence records
- **Retry Eligibility**: `YES`
- **Candidate Domain**: Domain K

## Original Learning Payload (100% Preserved)
**RULE**:
Decision models executing routing, classification, or scoring MUST extract categorical logits directly from targeted token positions in a single forward pass via `torch.no_grad()` evaluation. They MUST NOT instantiate an autoregressive generation loop (`generate()`) or invoke `LogitsProcessorList`.

**WHY**:
Running autoregressive `.generate()` introduces severe architectural failure modes:
1. KV cache initialization and allocation overhead ($\sim 10\text{--}50\times$ slower execution).
2. Uncontrolled generation drift (emitting punctuation, whitespace, or hallucinated explanations instead of specified choice tokens).
3. Non-deterministic temperature sampling and greedy search decoding latency traps.
4. Memory fragmentation from step-by-step tensor appending in the decoding loop.

**WHEN TO APPLY**:
All classification, moderation, intent routing, LLM-as-a-judge scoring, and vision inspection services deployed in production low-latency pipelines ($<10\text{ ms}$).

**VERIFIED IMPLEMENTATION PATTERN**:
```python
import torch
import torch.nn.functional as F
from typing import Dict, List

@torch.inference_mode()
def execute_single_pass_decision(
    model: torch.nn.Module,
    input_ids: torch.Tensor,
    attention_mask: torch.Tensor,
    target_token_indices: List[int],
    decision_position: int = -1
) -> Dict[int, float]:
    """
    Executes a calibrated decision in exactly one forward pass without generating tokens.
    """
    # Explicit single forward pass
    outputs = model(
        input_ids=input_ids,
        attention_mask=attention_mask,
        use_cache=False,
        return_dict=True
    )
    
    # Extract logits at the designated decision token index (typically the final token)
    # Shape: [batch_size, hidden_dim/vocab_size]
    final_logits = outputs.logits[:, decision_position, :]
    
    # Filter only target token logits (e.g., Yes/No, Class A/B/C)
    target_tensor = torch.tensor(target_token_indices, device=final_logits.device, dtype=torch.long)
    filtered_logits = final_logits.index_select(dim=-1, index=target_tensor)
    
    # Compute normalized, calibrated probabilities over candidate set
    probabilities = F.softmax(filtered_logits, dim=-1)

## Quality Gate Validation Dimensions
```json
{
  "validator_version": "0.1.0",
  "validated_at": "2026-12-12T11:33:21.338Z",
  "decision": "REJECT",
  "decision_reason": "Rejected fail-closed: MISSING_SOURCE_URI: Knowledge has no source URL or locator; NO_EVIDENCE_RECORDS: Knowledge item has zero associated evidence records",
  "recommended_action": "REJECT_FAIL_CLOSED",
  "confidence_score": 0,
  "confidence_justification": "Evaluated across 7 dimensions (Score: 0%). Source=FAIL (UNTRUSTED_EXTERNAL), Evidence=WARN (0 effective sources), Correctness=PASS, Reusability=PASS, Completeness=PASS, Freshness=WARN, Conflict=PASS.",
  "item": {
    "id": "cand-1797075201338",
    "title": "Single-Pass Logit Extraction Invariant (Zero-Token Decision Routing)",
    "category": "ENGINEERING_PATTERN",
    "domain": "ARCHITECTURE",
    "source_id": "hf-liquidai-d1-3b-learnings",
    "source_uri": "",
    "source_version": "HEAD",
    "content_hash": "f89840dd69ee2093cf059a46aac3cd9e13afea0dde7a01782d728cfb5b17f2f2"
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
        "Harvested/verified timestamp recorded: 2026-12-12T11:33:21.338Z"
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
  "auth_token": "71cb29afc2c698501fe29c8de9ac1a9fcf644bfef7b40ef8bfb35d54bd4fd3cf"
}
```

## Remediation Checklist to Enable Promotion
- [ ] Verify empirical reproducibility on isolated sandbox fixture.
- [ ] Add missing implementation code block or negative constraint.
- [ ] Authorize human signature token if targeting Core laws or Domain M.
