# Candidate Directive: [CD-C986] Sequence-Parallel Ring Communication Buffer Alignment Invariant

<!-- PROVENANCE_START
{
  "source_repository": "hf-francisring-prism-learnings",
  "source_url": "unknown",
  "source_version": "HEAD",
  "license": "Open-Source",
  "timestamp": "2026-12-12T13:57:55.884Z",
  "ai_provider": "universal-multi-artifact-distributor",
  "generator_version": "2.0.0-universal",
  "learning_id": "LEARN-EVO-hf-francisring-prism-learnings",
  "canonical_classification": "candidate_directive"
}
PROVENANCE_END -->
> **Provenance**: Harvested from [hf-francisring-prism-learnings](unknown) (Revision: `HEAD`).  
> **License**: Open-Source | **Timestamp**: `2026-12-12T13:57:55.884Z`  
> **Learning ID**: `LEARN-EVO-hf-francisring-prism-learnings`


## Lifecycle Status
- **Current Status**: `QUARANTINED_REJECT`
- **Rejection / Holding Reason**: Rejected fail-closed: MISSING_SOURCE_URI: Knowledge has no source URL or locator; NO_EVIDENCE_RECORDS: Knowledge item has zero associated evidence records
- **Retry Eligibility**: `YES`
- **Candidate Domain**: Domain H

## Original Learning Payload (100% Preserved)
**RULE**:
When `sp_size > 1` (Sequence Parallelism enabled), all tensor chunks communicated across the distributed process group MUST be explicitly padded to an exact multiple of the block size ($S_{\text{block}}$) used by the local sparse attention kernel BEFORE calling non-blocking collective operations (`all_to_all_single` or `P2P send/recv`). The chunk length metadata MUST accompany the buffer or be statically derived from the global sequence length invariant.

**WHY**:
Dynamic sparse attention relies on fixed-size tiling (e.g., $64 \times 64$ blocks in FlashAttention-2 or Triton kernels). If sequence parallel distribution slices sequence length $L$ across $P$ ranks where $L \pmod P \neq 0$, ranks receive asymmetric buffer allocations. This causes CUDA stream hangs during NCCL collectives, silent memory corruption due to buffer overrun, or irregular tile indexing in downstream Triton kernels.

**WHEN TO APPLY**:
All distributed sequence-parallel diffusion transformer implementations where input resolutions can vary dynamically (e.g., native 2K, 1080p, square aspect ratios, variable temporal frame counts).

**VERIFIED IMPLEMENTATION PATTERN**:
```python
import torch
import torch.distributed as dist
from typing import Tuple

class SequenceParallelCommEngine:
    def __init__(self, sp_group: dist.ProcessGroup, block_size: int = 64):
        self.sp_group = sp_group
        self.sp_rank = dist.get_rank(sp_group)
        self.sp_size = dist.get_world_size(sp_group)
        self.block_size = block_size

    def partition_and_pad(self, x: torch.Tensor) -> Tuple[torch.Tensor, int]:
        """
        x: [B, L, D]
        Returns: local_x [B, L_local_padded, D], unpadded_local_len
        """
        B, L, D = x.shape
        # Global length must be divisible by (sp_size * block_size)
        aligned_unit = self.sp_size * self.block_size
        padding_needed = (aligned_unit - (L % aligned_unit)) % aligned_unit
        
        if padding_needed > 0:
            pad = torch.zeros((B, padding_needed, D), dtype=x.dtype, device=x.device)
            x_padded = torch.cat([x, pad], dim=1)
        else:
            x_padded = x
            
        total_padded_len = x_padded.shape[1]
        local_len = total_padded_len // self.sp_size
        
        # Local slice calculation
        start_idx = self.sp_rank * local_len
        end_idx = start_idx + local_len
        local_x = x_padded[:, start_idx:end_idx, :].contiguous()
        
        return local_x, L

    def unpad_and_gather(self, local_x: torch.Tensor, original_len: int) -> torch.Tensor:

## Quality Gate Validation Dimensions
```json
{
  "validator_version": "0.1.0",
  "validated_at": "2026-12-12T13:57:56.021Z",
  "decision": "REJECT",
  "decision_reason": "Rejected fail-closed: MISSING_SOURCE_URI: Knowledge has no source URL or locator; NO_EVIDENCE_RECORDS: Knowledge item has zero associated evidence records",
  "recommended_action": "REJECT_FAIL_CLOSED",
  "confidence_score": 0,
  "confidence_justification": "Evaluated across 7 dimensions (Score: 0%). Source=FAIL (UNTRUSTED_EXTERNAL), Evidence=WARN (0 effective sources), Correctness=PASS, Reusability=PASS, Completeness=PASS, Freshness=WARN, Conflict=PASS.",
  "item": {
    "id": "cand-1797083876021",
    "title": "Sequence-Parallel Ring Communication Buffer Alignment Invariant",
    "category": "ENGINEERING_PATTERN",
    "domain": "ARCHITECTURE",
    "source_id": "hf-francisring-prism-learnings",
    "source_uri": "",
    "source_version": "HEAD",
    "content_hash": "53e1e322ef68ea64ac04dab0b40e7d193cda41cfc8fb24b2584be35d04c312bd"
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
        "Harvested/verified timestamp recorded: 2026-12-12T13:57:56.021Z"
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
  "auth_token": "275e3d270753744953114d7a6cb89e39c9b492e7951117cb267641cebbb6ef5c"
}
```

## Remediation Checklist to Enable Promotion
- [ ] Verify empirical reproducibility on isolated sandbox fixture.
- [ ] Add missing implementation code block or negative constraint.
- [ ] Authorize human signature token if targeting Core laws or Domain M.
