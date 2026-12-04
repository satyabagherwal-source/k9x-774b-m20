# Candidate Directive: [CD-Q0LK] Block-Sparse Attention Indexer Support Isolation Invariant

<!-- PROVENANCE_START
{
  "source_repository": "hf-maxwell-model-maxwell-v1-flash-learnings",
  "source_url": "unknown",
  "source_version": "HEAD",
  "license": "Open-Source",
  "timestamp": "2026-12-04T15:47:14.543Z",
  "ai_provider": "universal-multi-artifact-distributor",
  "generator_version": "2.0.0-universal",
  "learning_id": "LEARN-EVO-hf-maxwell-model-maxwell-v1-flash-learnings",
  "canonical_classification": "candidate_directive"
}
PROVENANCE_END -->
> **Provenance**: Harvested from [hf-maxwell-model-maxwell-v1-flash-learnings](unknown) (Revision: `HEAD`).  
> **License**: Open-Source | **Timestamp**: `2026-12-04T15:47:14.543Z`  
> **Learning ID**: `LEARN-EVO-hf-maxwell-model-maxwell-v1-flash-learnings`


## Lifecycle Status
- **Current Status**: `QUARANTINED_REJECT`
- **Rejection / Holding Reason**: Rejected fail-closed: MISSING_SOURCE_URI: Knowledge has no source URL or locator; NO_EVIDENCE_RECORDS: Knowledge item has zero associated evidence records
- **Retry Eligibility**: `YES`
- **Candidate Domain**: Domain K

## Original Learning Payload (100% Preserved)
**RULE**:
In block-sparse KV attention systems (MBSA), the indexer selection mechanism MUST decouple the sequence into three strictly separated invariant regions:
1. Fixed Prefix Block Window (minimum $N_{\text{prefix}} \ge 8$ blocks) protecting BOS and prompt context.
2. Local Sliding Window (minimum $N_{\text{local}} \ge 8$ blocks) protecting recency and high-frequency autoregressive state.
3. Top-$K$ Remote Blocks (selected dynamically via learned low-rank projection from candidate pool $[N_{\text{prefix}}, N_{\text{current}} - N_{\text{local}}]$).
The remote indexer MUST NEVER be permitted to allocate its budget to either prefix or local blocks, and remote blocks MUST be sorted monotonically along temporal coordinates before flash attention kernel dispatch.

**WHY**:
Allowing the indexer to redundantly select local or prefix blocks wastes finite memory bandwidth (budget is capped at $4,096$ tokens). Disordered block indices violate cache-line coalesce invariants in custom block-sparse Triton/CUDA kernels, causing out-of-order memory accesses, thread divergence, and silent KV-cache corruption.

**WHEN TO APPLY**:
All block-sparse, long-context attention kernels with learned sparse indexers.

**VERIFIED IMPLEMENTATION PATTERN**:
```python
import torch
from typing import Tuple

def compute_mbsa_block_indices(
    indexer_logits: torch.Tensor,
    seq_len: int,
    block_size: int = 128,
    num_prefix_blocks: int = 8,
    num_local_blocks: int = 8,
    num_remote_blocks: int = 16
) -> torch.Tensor:
    """
    Computes valid block indices for MBSA kernel.
    Ensures non-overlapping prefix, local, and dynamically selected remote blocks.
    
    indexer_logits: [B, num_kv_groups, total_blocks]
    """
    total_blocks = (seq_len + block_size - 1) // block_size
    B, H, _ = indexer_logits.shape
    device = indexer_logits.device
    
    # 1. Base Prefix Indices
    prefix_indices = torch.arange(0, min(num_prefix_blocks, total_blocks), device=device)
    
    # 2. Local Sliding Window Indices (relative to current end of sequence)
    local_start = max(0, total_blocks - num_local_blocks)
    local_indices = torch.arange(local_start, total_blocks, device=device)
    
    # 3. Remote Selection Pool Masking
    # Remote candidates can only come from (num_prefix_blocks ... local_start - 1)
    if local_start > num_prefix_blocks:
        candidate_mask = torch.zeros(total_blocks, dtype=torch.bool, device=device)
        candidate_mask[num_prefix_blocks:local_start] = True

## Quality Gate Validation Dimensions
```json
{
  "validator_version": "0.1.0",
  "validated_at": "2026-12-04T15:47:14.695Z",
  "decision": "REJECT",
  "decision_reason": "Rejected fail-closed: MISSING_SOURCE_URI: Knowledge has no source URL or locator; NO_EVIDENCE_RECORDS: Knowledge item has zero associated evidence records",
  "recommended_action": "REJECT_FAIL_CLOSED",
  "confidence_score": 0,
  "confidence_justification": "Evaluated across 7 dimensions (Score: 0%). Source=FAIL (UNTRUSTED_EXTERNAL), Evidence=WARN (0 effective sources), Correctness=PASS, Reusability=PASS, Completeness=PASS, Freshness=WARN, Conflict=PASS.",
  "item": {
    "id": "cand-1796399234695",
    "title": "Block-Sparse Attention Indexer Support Isolation Invariant",
    "category": "ENGINEERING_PATTERN",
    "domain": "ARCHITECTURE",
    "source_id": "hf-maxwell-model-maxwell-v1-flash-learnings",
    "source_uri": "",
    "source_version": "HEAD",
    "content_hash": "0a840fd62bd669343ab879e7ccd5cbe380922136848258ecddbf63aebfb1f016"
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
        "Harvested/verified timestamp recorded: 2026-12-04T15:47:14.695Z"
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
  "auth_token": "c4d743b6e395a9a4257ad9e3f92bdc3280cc614b68465e4503a8331b9a1f8549"
}
```

## Remediation Checklist to Enable Promotion
- [ ] Verify empirical reproducibility on isolated sandbox fixture.
- [ ] Add missing implementation code block or negative constraint.
- [ ] Authorize human signature token if targeting Core laws or Domain M.
