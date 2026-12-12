# Candidate Directive: [CD-6BSP] Hybrid Linear-Conv / Full-Attention Layer Invariant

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
When implementing hybrid sequence backbones interleaving short-window causal convolutions and Grouped-Query Attention (GQA), the engine MUST maintain a strict separation between causal rolling convolution state buffers (`conv_L_cache`) and autoregressive KV caches. State mutation of the convolution ring buffer MUST NOT leak across sequence boundaries during batched single-pass evaluation.

**WHY**:
In architectures like LFM2 (`conv_L_cache: 3`), a 1D causal convolution operates over token history $t-2, t-1, t$. If inputs are batched with left-padding (`padding_side: "left"`), unmasked convolution operations will blur padding tokens into initial token embeddings, contaminating query representations and corrupting decision logits.

**WHEN TO APPLY**:
Any hybrid sequence architecture combining state-space models (SSM), finite impulse response (FIR) causal convolutions, or Mamba/RWKV layers with transformer attention heads in PyTorch/C++/CUDA kernels.

**VERIFIED IMPLEMENTATION PATTERN**:
```python
import torch
import torch.nn as nn
import torch.nn.functional as F

class CausalConv1dBlock(nn.Module):
    """
    Production-grade Causal 1D Convolution with explicit ring-buffer caching
    and left-pad masking to prevent pad contamination across sequence boundaries.
    """
    def __init__(self, dim: int, kernel_size: int = 3, bias: bool = False):
        super().__init__()
        self.dim = dim
        self.kernel_size = kernel_size
        self.conv = nn.Conv1d(
            in_channels=dim,
            out_channels=dim,
            kernel_size=kernel_size,
            groups=dim,  # Depthwise causal convolution
            padding=kernel_size - 1,
            bias=bias,
        )

    def forward(
        self, 
        x: torch.Tensor, 
        attention_mask: torch.Tensor | None = None
    ) -> torch.Tensor:
        # x shape: [batch_size, seq_len, dim]
        bsz, seq_len, dim = x.shape
        
        # Zero out left-padded positions before spatial convolution
        if attention_mask is not None:
            # attention_mask: [batch_size, seq_len], 1 = valid, 0 = pad
            x = x * attention_mask.unsqueeze(-1).to(dtype=x.dtype)
            
        # Transpose to [batch_size, dim, seq_len] for Conv1d
        x_conv = x.transpose(1, 2)
        out = self.conv(x_conv)

## Quality Gate Validation Dimensions
```json
{
  "validator_version": "0.1.0",
  "validated_at": "2026-12-12T11:33:21.333Z",
  "decision": "REJECT",
  "decision_reason": "Rejected fail-closed: MISSING_SOURCE_URI: Knowledge has no source URL or locator; NO_EVIDENCE_RECORDS: Knowledge item has zero associated evidence records",
  "recommended_action": "REJECT_FAIL_CLOSED",
  "confidence_score": 0,
  "confidence_justification": "Evaluated across 7 dimensions (Score: 0%). Source=FAIL (UNTRUSTED_EXTERNAL), Evidence=WARN (0 effective sources), Correctness=PASS, Reusability=PASS, Completeness=PASS, Freshness=WARN, Conflict=PASS.",
  "item": {
    "id": "cand-1797075201333",
    "title": "Hybrid Linear-Conv / Full-Attention Layer Invariant",
    "category": "ENGINEERING_PATTERN",
    "domain": "ARCHITECTURE",
    "source_id": "hf-liquidai-d1-3b-learnings",
    "source_uri": "",
    "source_version": "HEAD",
    "content_hash": "945d0418edd25e73f0dd2f34cec34c6385ab5573cb16be7f47b8c286dcdc0ed9"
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
        "Harvested/verified timestamp recorded: 2026-12-12T11:33:21.334Z"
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
  "auth_token": "c9310012f3f517057bb19167f844c1f2c0a1de550127eb0df70c626c502c04bf"
}
```

## Remediation Checklist to Enable Promotion
- [ ] Verify empirical reproducibility on isolated sandbox fixture.
- [ ] Add missing implementation code block or negative constraint.
- [ ] Authorize human signature token if targeting Core laws or Domain M.
