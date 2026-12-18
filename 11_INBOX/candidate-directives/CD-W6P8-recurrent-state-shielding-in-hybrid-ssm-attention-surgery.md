# Candidate Directive: [CD-W6P8] Recurrent-State Shielding in Hybrid SSM-Attention Surgery

<!-- PROVENANCE_START
{
  "source_repository": "hf-obliteratus-qwen4-35b-a3b-obliterated-learnings",
  "source_url": "unknown",
  "source_version": "HEAD",
  "license": "Open-Source",
  "timestamp": "2026-12-18T10:39:30.064Z",
  "ai_provider": "universal-multi-artifact-distributor",
  "generator_version": "2.0.0-universal",
  "learning_id": "LEARN-EVO-hf-obliteratus-qwen4-35b-a3b-obliterated-learnings",
  "canonical_classification": "candidate_directive"
}
PROVENANCE_END -->
> **Provenance**: Harvested from [hf-obliteratus-qwen4-35b-a3b-obliterated-learnings](unknown) (Revision: `HEAD`).  
> **License**: Open-Source | **Timestamp**: `2026-12-18T10:39:30.064Z`  
> **Learning ID**: `LEARN-EVO-hf-obliteratus-qwen4-35b-a3b-obliterated-learnings`


## Lifecycle Status
- **Current Status**: `QUARANTINED_REJECT`
- **Rejection / Holding Reason**: Rejected fail-closed: MISSING_SOURCE_URI: Knowledge has no source URL or locator; NO_EVIDENCE_RECORDS: Knowledge item has zero associated evidence records
- **Retry Eligibility**: `YES`
- **Candidate Domain**: Domain H

## Original Learning Payload (100% Preserved)
**RULE**:
When performing weight surgery, representation ablation, or directional orthogonalization on hybrid Recurrent/SSM-Transformer models (e.g., Gated DeltaNet, Mamba, Griffin, RWKV), the system MUST NEVER modify recurrent state transition operators, discretization projections, or temporal convolution weights (`A_log`, `dt_bias`, `conv1d.weight`, `conv1d.bias`). Weight surgery MUST be strictly confined to static linear down-projections (`out_proj`, `down_proj`).

**WHY**:
Modifying recurrent transition tensors breaks the Lipschitz continuity of the recurrence loop:
$$h_t = \alpha_t h_{t-1} + \beta_t (k_t^T v_t)$$
A shift $\Delta A$ in the recurrent log-decay parameters results in exponential amplification ($e^{\Delta A \cdot L}$) over sequence length $L$. Across a 1,048,576-token context window, even a $10^{-5}$ drift triggers numerical overflow (`NaN`), recurrent memory erasure, or zero associative recall in long-context retrieval needles.

**WHEN TO APPLY**:
Apply to any model merging, pruning, distillation, or unlearning pipeline operating on hybrid architectures containing linear attention, state space models (SSMs), or recurrent DeltaNet layers (e.g., Qwen4-MoE, Mamba-2, Jamba).

**VERIFIED IMPLEMENTATION PATTERN**:
```python
import torch
import torch.nn as nn
from typing import Dict, Set

IMMUTABLE_RECURRENT_SUBSTRINGS: Set[str] = {
    "conv1d",
    "A_log",
    "dt_bias",
    "dt_proj",
    "indexer",
    "router",
    "visual",
    "mtp"
}

def filter_surgical_parameters(
    model: nn.Module, 
    start_layer: int = 6, 
    end_layer: int = 39
) -> Dict[str, torch.Tensor]:
    """
    Isolates strictly surgical target parameters while applying zero-touch
    masks across recurrent state spaces, MoE routers, and vision modules.
    """
    surgical_targets: Dict[str, torch.Tensor] = {}
    
    for name, param in model.named_parameters():
        # Enforce structural boundary: only target intermediate text layers
        if not name.startswith("model.layers."):
            continue
            
        layer_idx = int(name.split(".")[2])
        if not (start_layer <= layer_idx <= end_layer):
            continue
            
        # Hard invariant: Recurrent state kernels must remain mathematically pristine

## Quality Gate Validation Dimensions
```json
{
  "validator_version": "0.1.0",
  "validated_at": "2026-12-18T10:39:30.279Z",
  "decision": "REJECT",
  "decision_reason": "Rejected fail-closed: MISSING_SOURCE_URI: Knowledge has no source URL or locator; NO_EVIDENCE_RECORDS: Knowledge item has zero associated evidence records",
  "recommended_action": "REJECT_FAIL_CLOSED",
  "confidence_score": 0,
  "confidence_justification": "Evaluated across 7 dimensions (Score: 0%). Source=FAIL (UNTRUSTED_EXTERNAL), Evidence=WARN (0 effective sources), Correctness=PASS, Reusability=PASS, Completeness=PASS, Freshness=WARN, Conflict=PASS.",
  "item": {
    "id": "cand-1797590370279",
    "title": "Recurrent-State Shielding in Hybrid SSM-Attention Surgery",
    "category": "ENGINEERING_PATTERN",
    "domain": "ARCHITECTURE",
    "source_id": "hf-obliteratus-qwen4-35b-a3b-obliterated-learnings",
    "source_uri": "",
    "source_version": "HEAD",
    "content_hash": "b3bccc7ee22b168107b0bf274a02bc4bc67d283e3784aada473ec0560f9754a8"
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
        "Harvested/verified timestamp recorded: 2026-12-18T10:39:30.280Z"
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
  "auth_token": "fe73e4957c866b364d5c06c290ce58f2f78358e8810817609adb60d98dc5eb86"
}
```

## Remediation Checklist to Enable Promotion
- [ ] Verify empirical reproducibility on isolated sandbox fixture.
- [ ] Add missing implementation code block or negative constraint.
- [ ] Authorize human signature token if targeting Core laws or Domain M.
