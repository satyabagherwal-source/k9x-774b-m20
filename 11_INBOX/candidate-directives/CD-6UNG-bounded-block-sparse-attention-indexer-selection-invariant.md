# Candidate Directive: [CD-6UNG] Bounded Block-Sparse Attention Indexer Selection Invariant

<!-- PROVENANCE_START
{
  "source_repository": "hf-maxwell-model-maxwell-v1-flash-learnings",
  "source_url": "unknown",
  "source_version": "HEAD",
  "license": "Open-Source",
  "timestamp": "2026-12-17T11:28:06.894Z",
  "ai_provider": "universal-multi-artifact-distributor",
  "generator_version": "2.0.0-universal",
  "learning_id": "LEARN-EVO-hf-maxwell-model-maxwell-v1-flash-learnings",
  "canonical_classification": "candidate_directive"
}
PROVENANCE_END -->
> **Provenance**: Harvested from [hf-maxwell-model-maxwell-v1-flash-learnings](unknown) (Revision: `HEAD`).  
> **License**: Open-Source | **Timestamp**: `2026-12-17T11:28:06.894Z`  
> **Learning ID**: `LEARN-EVO-hf-maxwell-model-maxwell-v1-flash-learnings`


## Lifecycle Status
- **Current Status**: `QUARANTINED_REJECT`
- **Rejection / Holding Reason**: Rejected fail-closed: MISSING_SOURCE_URI: Knowledge has no source URL or locator; NO_EVIDENCE_RECORDS: Knowledge item has zero associated evidence records
- **Retry Eligibility**: `YES`
- **Candidate Domain**: Domain K

## Original Learning Payload (100% Preserved)
**RULE**:
In block-sparse long-context attention mechanisms utilizing learned indexers, the query-key routing pipeline MUST enforce a disjoint partition between static structural anchors (prefix window and local window) and dynamic remote blocks. The dynamic remote candidate pool MUST explicitly mask out indices belonging to $[0, N_{\text{prefix}})$ and $[\text{current\_block} - N_{\text{local}} + 1, \text{current\_block}]$. The final gathered support blocks MUST be sorted in ascending chronological order prior to key-value gather kernels to preserve causal flash-attention hardware alignment.

**WHY**:
Failure to mask prefix and local blocks from the indexer's Top-$K$ candidate selection results in redundant retrieval of blocks that are already hardcoded into the attention support window. This shrinks the effective dynamic context coverage by up to 50% and causes catastrophic memory access thrashing when identical block indices are gathered multiple times into fused flash-attention SRAM tiles.

**WHEN TO APPLY**:
Any block-sparse, chunked, or indexed attention kernel (such as Maxwell MBSA, DeepSeek-V3/R1 Sparse Attention, NSA, or Longformer-style hybrid architectures) operating over context windows $\ge 64\text{K}$ tokens.

**VERIFIED IMPLEMENTATION PATTERN**:
```python
import torch
from typing import Tuple

def select_mbsa_support_blocks(
    indexer_scores: torch.Tensor,     # (batch, num_groups, num_blocks)
    current_block_idx: int,
    prefix_blocks: int = 8,
    local_blocks: int = 8,
    remote_topk: int = 16
) -> torch.Tensor:
    """
    Computes sorted, de-duplicated support block indices for causal MBSA attention.
    Total budget: prefix_blocks + local_blocks + remote_topk <= 32.
    """
    total_blocks = indexer_scores.shape[-1]
    batch_size, num_groups, _ = indexer_scores.shape
    device = indexer_scores.device
    
    # 1. Define Static Structural Block Ranges
    prefix_set = torch.arange(0, min(prefix_blocks, current_block_idx + 1), device=device)
    local_start = max(0, current_block_idx - local_blocks + 1)
    local_set = torch.arange(local_start, current_block_idx + 1, device=device)
    
    # 2. Mask Static Blocks and Future (Causal) Blocks from Dynamic Search Pool
    candidate_mask = torch.ones(total_blocks, dtype=torch.bool, device=device)
    candidate_mask[prefix_set] = False
    candidate_mask[local_set] = False
    if current_block_idx + 1 < total_blocks:
        candidate_mask[current_block_idx + 1:] = False # Causal isolation
        
    masked_scores = indexer_scores.clone()
    masked_scores[..., ~candidate_mask] = -float('inf')
    
    # 3. Dynamic Top-K Remote Block Selection
    available_dynamic = candidate_mask.sum().item()
    k_actual = min(remote_topk, available_dynamic)
    
    if k_actual > 0:

## Quality Gate Validation Dimensions
```json
{
  "validator_version": "0.1.0",
  "validated_at": "2026-12-17T11:28:07.084Z",
  "decision": "REJECT",
  "decision_reason": "Rejected fail-closed: MISSING_SOURCE_URI: Knowledge has no source URL or locator; NO_EVIDENCE_RECORDS: Knowledge item has zero associated evidence records",
  "recommended_action": "REJECT_FAIL_CLOSED",
  "confidence_score": 0,
  "confidence_justification": "Evaluated across 7 dimensions (Score: 0%). Source=FAIL (UNTRUSTED_EXTERNAL), Evidence=WARN (0 effective sources), Correctness=PASS, Reusability=PASS, Completeness=PASS, Freshness=WARN, Conflict=PASS.",
  "item": {
    "id": "cand-1797506887084",
    "title": "Bounded Block-Sparse Attention Indexer Selection Invariant",
    "category": "ENGINEERING_PATTERN",
    "domain": "ARCHITECTURE",
    "source_id": "hf-maxwell-model-maxwell-v1-flash-learnings",
    "source_uri": "",
    "source_version": "HEAD",
    "content_hash": "1e4684be95fa0b427bdb76d6397d174c815e5023dea91a55e12c11a833d8848b"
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
        "Harvested/verified timestamp recorded: 2026-12-17T11:28:07.084Z"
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
  "auth_token": "4001b78c16c2614621d145502b3e437cf5f049a605b74c494986b9b96c17f9c5"
}
```

## Remediation Checklist to Enable Promotion
- [ ] Verify empirical reproducibility on isolated sandbox fixture.
- [ ] Add missing implementation code block or negative constraint.
- [ ] Authorize human signature token if targeting Core laws or Domain M.
