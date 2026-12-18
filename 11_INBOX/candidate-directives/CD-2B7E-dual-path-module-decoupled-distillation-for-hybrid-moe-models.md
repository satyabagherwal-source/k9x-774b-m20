# Candidate Directive: [CD-2B7E] Dual-Path Module-Decoupled Distillation for Hybrid-MoE Models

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
- **Candidate Domain**: Domain K

## Original Learning Payload (100% Preserved)
**RULE**:
When fine-tuning or distilling hybrid linear-attention/sparse MoE models for token efficiency, the engineer MUST decouple the loss optimization across architectural modules: MoE router and MLP projection matrices MUST be trained against downstream task reward and entropy-sparing token penalties, while self-attention query/key/value projection matrices MUST be constrained with a KL-divergence anchor against the teacher model. Optimization MUST NOT apply a global length-penalty scalar across all model layers uniformly.

**WHY**:
Global sequence length penalties cause "reasoning collapse": the model abruptly omits necessary sanity checks, variable tracking, and edge-case testing, destroying performance on complex logic benchmarks (AIME, DeepSWE). Conversely, updating attention weights with aggressive distillation degrades long-context associative retrieval. Decoupling ensures that attention maps retain full context-retrieval fidelity while MoE routing selectively skips redundant reasoning tokens.

**WHEN TO APPLY**:
Apply to any hybrid recurrent/linear-attention MoE model (e.g., Qwen-MoE, Jamba, Mamba-MoE) during on-policy post-training, reasoning distillation, or RL fine-tuning.

**VERIFIED IMPLEMENTATION PATTERN**:
```python
import torch
import torch.nn as nn
import torch.nn.functional as F
from typing import Dict, Tuple

class ModuleDecoupledLoss(nn.Module):
    """
    Decoupled loss for Hybrid MoE reasoning models.
    Applies KL-divergence anchoring to attention projections and
    entropy-sparing length rewards to routed expert blocks.
    """
    def __init__(
        self,
        kl_weight: float = 0.5,
        entropy_threshold: float = 2.4,
        entropy_penalty_coeff: float = 0.05
    ) -> None:
        super().__init__()
        self.kl_weight = kl_weight
        self.entropy_threshold = entropy_threshold
        self.entropy_penalty_coeff = entropy_penalty_coeff

    def forward(
        self,
        student_logits: torch.Tensor,
        teacher_logits: torch.Tensor,
        student_attention_states: Dict[str, torch.Tensor],
        teacher_attention_states: Dict[str, torch.Tensor],
        router_logits: torch.Tensor,
        labels: torch.Tensor
    ) -> Tuple[torch.Tensor, Dict[str, float]]:
        # 1. Base Task Cross-Entropy on valid label tokens
        shift_logits = student_logits[..., :-1, :].contiguous()
        shift_labels = labels[..., 1:].contiguous()
        loss_ce = F.cross_entropy(
            shift_logits.view(-1, shift_logits.size(-1)),
            shift_labels.view(-1),
            ignore_index=-100

## Quality Gate Validation Dimensions
```json
{
  "validator_version": "0.1.0",
  "validated_at": "2026-12-18T17:44:10.294Z",
  "decision": "REJECT",
  "decision_reason": "Rejected fail-closed: MISSING_SOURCE_URI: Knowledge has no source URL or locator; NO_EVIDENCE_RECORDS: Knowledge item has zero associated evidence records",
  "recommended_action": "REJECT_FAIL_CLOSED",
  "confidence_score": 0,
  "confidence_justification": "Evaluated across 7 dimensions (Score: 0%). Source=FAIL (UNTRUSTED_EXTERNAL), Evidence=WARN (0 effective sources), Correctness=PASS, Reusability=PASS, Completeness=PASS, Freshness=WARN, Conflict=PASS.",
  "item": {
    "id": "cand-1797615850293",
    "title": "Dual-Path Module-Decoupled Distillation for Hybrid-MoE Models",
    "category": "ENGINEERING_PATTERN",
    "domain": "ARCHITECTURE",
    "source_id": "hf-ukisai-swift-qwen4-35b-a3b-learnings",
    "source_uri": "",
    "source_version": "HEAD",
    "content_hash": "8222eb8ed4bd2122f00a25e72dc088c03175864e0e59de4279b6d3774a5632ef"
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
        "Harvested/verified timestamp recorded: 2026-12-18T17:44:10.294Z"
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
  "auth_token": "c8d9555183e290b4404b579ba06b82c2a0492142604ff65e8c06a8be867a8761"
}
```

## Remediation Checklist to Enable Promotion
- [ ] Verify empirical reproducibility on isolated sandbox fixture.
- [ ] Add missing implementation code block or negative constraint.
- [ ] Authorize human signature token if targeting Core laws or Domain M.
