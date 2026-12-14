# Candidate Directive: [CD-JG0M] Sequence-Parallel Dynamic Sparse Mask Sharding Invariant

<!-- PROVENANCE_START
{
  "source_repository": "hf-francisring-prism-learnings",
  "source_url": "unknown",
  "source_version": "HEAD",
  "license": "Open-Source",
  "timestamp": "2026-12-14T09:26:55.536Z",
  "ai_provider": "universal-multi-artifact-distributor",
  "generator_version": "2.0.0-universal",
  "learning_id": "LEARN-EVO-hf-francisring-prism-learnings",
  "canonical_classification": "candidate_directive"
}
PROVENANCE_END -->
> **Provenance**: Harvested from [hf-francisring-prism-learnings](unknown) (Revision: `HEAD`).  
> **License**: Open-Source | **Timestamp**: `2026-12-14T09:26:55.536Z`  
> **Learning ID**: `LEARN-EVO-hf-francisring-prism-learnings`


## Lifecycle Status
- **Current Status**: `QUARANTINED_REJECT`
- **Rejection / Holding Reason**: Rejected fail-closed: MISSING_SOURCE_URI: Knowledge has no source URL or locator; NO_EVIDENCE_RECORDS: Knowledge item has zero associated evidence records
- **Retry Eligibility**: `YES`
- **Candidate Domain**: Domain K

## Original Learning Payload (100% Preserved)
**RULE**:
When sharding multimodal token sequences across distributed ranks under Sequence Parallelism (`sp_size > 1`) using sparse attention kernels, the system **MUST NOT** compute attention masks using global absolute indices inside the local kernel execution. The system **MUST** transform global block indices to rank-local relative offsets before invoking hardware-accelerated sparse attention operators (e.g., FlashAttention / Block-Sparse kernels), and **MUST** synchronize ring communicator buffer offsets using deterministic token-count assertions.

**WHY**:
Failure to map global dynamic indices to rank-local sequence chunks causes invalid GPU memory offsets, illegal memory access crashes (`CUDA error: an illegal memory access was encountered`), or silent corruption where GPU ranks compute attention against incorrect temporal frames or uninitialized buffer padding.

**WHEN TO APPLY**:
Apply to any distributed Transformer runtime where sequence parallelism (`sp_size > 1`, RingAttention, Ulysses, or Megatron-SP) is combined with dynamic block-sparse, windowed, or routed attention across multimodal inputs (Audio, Video, Text).

**VERIFIED IMPLEMENTATION PATTERN**:
```python
import torch
import torch.distributed as dist
from typing import Tuple

def compute_rank_local_sparse_block_indices(
    global_block_indices: torch.Tensor,
    rank: int,
    sp_size: int,
    total_tokens: int,
    block_size: int
) -> Tuple[torch.Tensor, torch.Tensor]:
    """
    Translates global sparse block indices to rank-local block coordinates
    and generates an explicit boolean validity mask for the local chunk.
    
    Invariants:
    - total_tokens must be divisible by (sp_size * block_size)
    - local_token_count == total_tokens // sp_size
    - Out-of-bounds cross-rank indices are explicitly masked out, not dropped,
      preserving static tensor shapes required for CUDA graph captures.
    """
    assert total_tokens % (sp_size * block_size) == 0, (
        f"Total tokens {total_tokens} must align with sp_size {sp_size} "
        f"and block_size {block_size}."
    )
    
    tokens_per_rank = total_tokens // sp_size
    blocks_per_rank = tokens_per_rank // block_size
    
    global_start_block = rank * blocks_per_rank
    global_end_block = (rank + 1) * blocks_per_rank
    
    # Identify which global indices fall within this rank's sequence chunk
    is_local_block = (global_block_indices >= global_start_block) & (global_block_indices < global_end_block)
    
    # Re-reference to local chunk coordinates: [0, blocks_per_rank)
    # Invalid indices clamped to 0 to maintain shape, but masked by validity flag
    local_block_indices = torch.where(

## Quality Gate Validation Dimensions
```json
{
  "validator_version": "0.1.0",
  "validated_at": "2026-12-14T09:26:55.701Z",
  "decision": "REJECT",
  "decision_reason": "Rejected fail-closed: MISSING_SOURCE_URI: Knowledge has no source URL or locator; NO_EVIDENCE_RECORDS: Knowledge item has zero associated evidence records",
  "recommended_action": "REJECT_FAIL_CLOSED",
  "confidence_score": 0,
  "confidence_justification": "Evaluated across 7 dimensions (Score: 0%). Source=FAIL (UNTRUSTED_EXTERNAL), Evidence=WARN (0 effective sources), Correctness=PASS, Reusability=PASS, Completeness=PASS, Freshness=WARN, Conflict=PASS.",
  "item": {
    "id": "cand-1797240415701",
    "title": "Sequence-Parallel Dynamic Sparse Mask Sharding Invariant",
    "category": "ENGINEERING_PATTERN",
    "domain": "ARCHITECTURE",
    "source_id": "hf-francisring-prism-learnings",
    "source_uri": "",
    "source_version": "HEAD",
    "content_hash": "ed5d1e8a300dcdd4cda2d999b40e2ccf93dd3faebaa7c04264f7582e84234b4c"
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
        "Harvested/verified timestamp recorded: 2026-12-14T09:26:55.701Z"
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
  "auth_token": "e26076f28c61661fa4e3a83995b9956556809655b73c02b279cdba05c6166c61"
}
```

## Remediation Checklist to Enable Promotion
- [ ] Verify empirical reproducibility on isolated sandbox fixture.
- [ ] Add missing implementation code block or negative constraint.
- [ ] Authorize human signature token if targeting Core laws or Domain M.
