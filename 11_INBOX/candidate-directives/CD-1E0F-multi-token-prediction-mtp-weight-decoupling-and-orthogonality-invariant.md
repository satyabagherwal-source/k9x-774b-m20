# Candidate Directive: [CD-1E0F] Multi-Token Prediction (MTP) Weight Decoupling and Orthogonality Invariant

<!-- PROVENANCE_START
{
  "source_repository": "hf-blackfrost-ai-cyber-frost-35b-learnings",
  "source_url": "unknown",
  "source_version": "HEAD",
  "license": "Open-Source",
  "timestamp": "2026-12-18T13:03:30.941Z",
  "ai_provider": "universal-multi-artifact-distributor",
  "generator_version": "2.0.0-universal",
  "learning_id": "LEARN-EVO-hf-blackfrost-ai-cyber-frost-35b-learnings",
  "canonical_classification": "candidate_directive"
}
PROVENANCE_END -->
> **Provenance**: Harvested from [hf-blackfrost-ai-cyber-frost-35b-learnings](unknown) (Revision: `HEAD`).  
> **License**: Open-Source | **Timestamp**: `2026-12-18T13:03:30.941Z`  
> **Learning ID**: `LEARN-EVO-hf-blackfrost-ai-cyber-frost-35b-learnings`


## Lifecycle Status
- **Current Status**: `QUARANTINED_REJECT`
- **Rejection / Holding Reason**: Rejected fail-closed: MISSING_SOURCE_URI: Knowledge has no source URL or locator; NO_EVIDENCE_RECORDS: Knowledge item has zero associated evidence records
- **Retry Eligibility**: `YES`
- **Candidate Domain**: Domain K

## Original Learning Payload (100% Preserved)
**RULE**:
When loading, merging, or fine-tuning models equipped with speculative Multi-Token Prediction (MTP) heads and low-rank adapters (LoRA/DWM), the auxiliary speculative prediction parameters (`mtp.*`) MUST be updated and saved independently without altering base model layers, and any adapter merge applied to primary feed-forward/projection layers MUST satisfy an orthogonality boundary check ($\max|\Delta W \cdot W_{\text{frozen}}^T| \le \epsilon$).

**WHY**:
MTP heads rely on representations calibrated precisely to the upstream hidden representations. If LoRA adapters trained on standard causal loss are blindly blended into both base blocks and MTP layers, or if MTP layers are modified during domain alignment without freezing base vision/text projections, the draft token acceptance rate collapses, reducing speculative decoding throughput to zero (or negative throughput due to speculation rejection overhead).

**WHEN TO APPLY**:
Multi-task LoRA merging, speculative-head updates, or model surgical weight transplants across any LLM deploying auxiliary prediction heads (DeepSeek MTP, Qwen4 MTP, Medusa).

**VERIFIED IMPLEMENTATION PATTERN**:
```python
from typing import Dict
import torch

def surgical_mtp_weight_merge(
    base_state_dict: Dict[str, torch.Tensor],
    mtp_update_dict: Dict[str, torch.Tensor],
    lora_deltas: Dict[str, torch.Tensor],
    orthogonality_threshold: float = 1e-5
) -> Dict[str, torch.Tensor]:
    merged_dict = {}
    
    # 1. Verify and merge LoRA onto main transformer ONLY
    for key, weight in base_state_dict.items():
        if key.startswith("mtp."):
            continue  # Do not blend general LoRAs into MTP blindly
            
        if key in lora_deltas:
            delta = lora_deltas[key].to(weight.device, dtype=weight.dtype)
            
            # Orthogonality/Drift check
            w_flat = weight.view(weight.shape[0], -1).float()
            d_flat = delta.view(delta.shape[0], -1).float()
            overlap = torch.norm(torch.mm(d_flat, w_flat.t())) / (torch.norm(w_flat) * torch.norm(d_flat))
            
            if overlap.item() > orthogonality_threshold:
                raise ValueError(f"Weight corruption hazard: Adapter {key} violates orthogonality threshold: {overlap.item()}")
                
            merged_dict[key] = weight + delta
        else:
            merged_dict[key] = weight.clone()

    # 2. Inject updated MTP speculative tensors byte-for-byte
    for mtp_key, mtp_tensor in mtp_update_dict.items():
        assert mtp_key.startswith("mtp."), f"Invalid tensor destination: {mtp_key}"
        merged_dict[mtp_key] = mtp_tensor.clone()
        
    return merged_dict
```

## Quality Gate Validation Dimensions
```json
{
  "validator_version": "0.1.0",
  "validated_at": "2026-12-18T13:03:31.118Z",
  "decision": "REJECT",
  "decision_reason": "Rejected fail-closed: MISSING_SOURCE_URI: Knowledge has no source URL or locator; NO_EVIDENCE_RECORDS: Knowledge item has zero associated evidence records",
  "recommended_action": "REJECT_FAIL_CLOSED",
  "confidence_score": 0,
  "confidence_justification": "Evaluated across 7 dimensions (Score: 0%). Source=FAIL (UNTRUSTED_EXTERNAL), Evidence=WARN (0 effective sources), Correctness=PASS, Reusability=PASS, Completeness=PASS, Freshness=WARN, Conflict=PASS.",
  "item": {
    "id": "cand-1797599011118",
    "title": "Multi-Token Prediction (MTP) Weight Decoupling and Orthogonality Invariant",
    "category": "ENGINEERING_PATTERN",
    "domain": "ARCHITECTURE",
    "source_id": "hf-blackfrost-ai-cyber-frost-35b-learnings",
    "source_uri": "",
    "source_version": "HEAD",
    "content_hash": "83323fee7729c2c4d113b1634cb26faa6590f887cd52b8fde99de4a311bd7214"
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
        "Harvested/verified timestamp recorded: 2026-12-18T13:03:31.118Z"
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
  "auth_token": "9670594cc429d2cb0328848a80a659baab35b386dbd5a12bdc1c0cebf83e6727"
}
```

## Remediation Checklist to Enable Promotion
- [ ] Verify empirical reproducibility on isolated sandbox fixture.
- [ ] Add missing implementation code block or negative constraint.
- [ ] Authorize human signature token if targeting Core laws or Domain M.
