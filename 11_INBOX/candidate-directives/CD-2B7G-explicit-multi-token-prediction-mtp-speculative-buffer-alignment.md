# Candidate Directive: [CD-2B7G] Explicit Multi-Token Prediction (MTP) Speculative Buffer Alignment

<!-- PROVENANCE_START
{
  "source_repository": "hf-ukisai-swift-qwen4-35b-a3b-learnings",
  "source_url": "unknown",
  "source_version": "HEAD",
  "license": "Open-Source",
  "timestamp": "2026-12-18T17:44:10.085Z",
  "ai_provider": "universal-multi-artifact-distributor",
  "generator_version": "2.0.0-universal",
  "learning_id": "LEARN-EVO-hf-ukisai-swift-qwen4-35b-a3b-learnings",
  "canonical_classification": "candidate_directive"
}
PROVENANCE_END -->
> **Provenance**: Harvested from [hf-ukisai-swift-qwen4-35b-a3b-learnings](unknown) (Revision: `HEAD`).  
> **License**: Open-Source | **Timestamp**: `2026-12-18T17:44:10.085Z`  
> **Learning ID**: `LEARN-EVO-hf-ukisai-swift-qwen4-35b-a3b-learnings`


## Lifecycle Status
- **Current Status**: `QUARANTINED_REJECT`
- **Rejection / Holding Reason**: Rejected fail-closed: MISSING_SOURCE_URI: Knowledge has no source URL or locator; NO_EVIDENCE_RECORDS: Knowledge item has zero associated evidence records
- **Retry Eligibility**: `YES`
- **Candidate Domain**: Domain H

## Original Learning Payload (100% Preserved)
**RULE**:
When serving or executing autoregressive generation with hybrid MTP (Multi-Token Prediction) heads sharing primary embeddings, the KV-cache management engine MUST allocate secondary cache pointers for each speculative verification stage and enforce an atomic rollback of both the KV-cache index and linear SSM state variables upon draft token rejection. Speculative draft tokens MUST NOT advance recurrent linear attention states permanently until acceptance verification is complete.

**WHY**:
In standard Transformer models, speculative rejection simply rolls back the KV cache sequence index. In hybrid architectures containing linear attention or SSM state variables (`mamba_ssm_dtype: float32`, `linear_conv_kernel_dim: 4`), internal state updates are non-commutative and recurrent. Mutating the recurrent hidden state with unverified speculative tokens causes permanent state corruption across all subsequent generation steps if the draft token is rejected.

**WHEN TO APPLY**:
Any inference server (e.g., vLLM, TensorRT-LLM, Hugging Face generation) hosting models with speculative MTP heads combined with recurrent/SSM or linear-attention layers (e.g., Qwen4 hybrid configurations).

**VERIFIED IMPLEMENTATION PATTERN**:
```python
import torch
from typing import List, Tuple, Optional

class HybridSpeculativeRolloutGuard:
    """
    Guards recurrent SSM states and full-attention KV caches during
    speculative MTP multi-token rollouts.
    """
    def __init__(self, num_layers: int, hidden_size: int, ssm_state_size: int):
        self.num_layers = num_layers
        self.hidden_size = hidden_size
        self.ssm_state_size = ssm_state_size

    def speculative_step(
        self,
        model,
        draft_tokens: torch.Tensor,
        current_ssm_states: List[torch.Tensor],
        current_kv_caches: List[torch.Tensor],
        seq_idx: int
    ) -> Tuple[torch.Tensor, List[torch.Tensor], List[torch.Tensor], int]:
        # 1. Take atomic deep-copy / snapshot of recurrent linear SSM states
        # Cloned in float32 matching mamba_ssm_dtype invariant
        ssm_snapshots = [s.clone() for s in current_ssm_states]
        original_seq_idx = seq_idx

        # 2. Run speculative verification forward pass
        verified_tokens, accepted_mask = model.verify_draft(
            tokens=draft_tokens,
            ssm_states=current_ssm_states,
            kv_caches=current_kv_caches,
            seq_idx=seq_idx
        )

        num_accepted = int(accepted_mask.sum().item())

        if num_accepted < len(draft_tokens):
            # Rollback SSM states from saved snapshots

## Quality Gate Validation Dimensions
```json
{
  "validator_version": "0.1.0",
  "validated_at": "2026-12-18T17:44:10.299Z",
  "decision": "REJECT",
  "decision_reason": "Rejected fail-closed: MISSING_SOURCE_URI: Knowledge has no source URL or locator; NO_EVIDENCE_RECORDS: Knowledge item has zero associated evidence records",
  "recommended_action": "REJECT_FAIL_CLOSED",
  "confidence_score": 0,
  "confidence_justification": "Evaluated across 7 dimensions (Score: 0%). Source=FAIL (UNTRUSTED_EXTERNAL), Evidence=WARN (0 effective sources), Correctness=PASS, Reusability=PASS, Completeness=PASS, Freshness=WARN, Conflict=PASS.",
  "item": {
    "id": "cand-1797615850299",
    "title": "Explicit Multi-Token Prediction (MTP) Speculative Buffer Alignment",
    "category": "ENGINEERING_PATTERN",
    "domain": "ARCHITECTURE",
    "source_id": "hf-ukisai-swift-qwen4-35b-a3b-learnings",
    "source_uri": "",
    "source_version": "HEAD",
    "content_hash": "42ce64d3d13096573465946829d81c13cbec7d7044d48c3dfda306804df7e7d6"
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
        "Harvested/verified timestamp recorded: 2026-12-18T17:44:10.299Z"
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
  "auth_token": "7d35133124c5b1d31ca4c7376ee53d4b6cb554767609dcbfe5ebc46877be9117"
}
```

## Remediation Checklist to Enable Promotion
- [ ] Verify empirical reproducibility on isolated sandbox fixture.
- [ ] Add missing implementation code block or negative constraint.
- [ ] Authorize human signature token if targeting Core laws or Domain M.
