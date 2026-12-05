# Candidate Directive: [CD-MXCU] Precision Isolation for Hybrid SSM-Transformer State Accumulation

<!-- PROVENANCE_START
{
  "source_repository": "hf-apple-lensvlm-9b-learnings",
  "source_url": "unknown",
  "source_version": "HEAD",
  "license": "Open-Source",
  "timestamp": "2026-12-05T09:28:35.751Z",
  "ai_provider": "universal-multi-artifact-distributor",
  "generator_version": "2.0.0-universal",
  "learning_id": "LEARN-EVO-hf-apple-lensvlm-9b-learnings",
  "canonical_classification": "candidate_directive"
}
PROVENANCE_END -->
> **Provenance**: Harvested from [hf-apple-lensvlm-9b-learnings](unknown) (Revision: `HEAD`).  
> **License**: Open-Source | **Timestamp**: `2026-12-05T09:28:35.751Z`  
> **Learning ID**: `LEARN-EVO-hf-apple-lensvlm-9b-learnings`


## Lifecycle Status
- **Current Status**: `QUARANTINED_REJECT`
- **Rejection / Holding Reason**: Rejected fail-closed: MISSING_SOURCE_URI: Knowledge has no source URL or locator; NO_EVIDENCE_RECORDS: Knowledge item has zero associated evidence records
- **Retry Eligibility**: `YES`
- **Candidate Domain**: Domain G

## Original Learning Payload (100% Preserved)
**RULE**:
When combining Recurrent/State-Space Linear Attention with standard Transformer blocks over ultra-long contexts ($L \ge 65{,}536$), the SSM internal recurrence state and state-transition convolutions MUST be computed and preserved in `float32` precision, regardless of whether the feed-forward networks (FFN) and attention projections run in `bfloat16` or `float16`.

**WHY**:
Linear attention and SSM blocks compute state representations via recursive formulations of the form $h_t = \bar{A} h_{t-1} + \bar{B} x_t$. In `bfloat16`, the 7-bit mantissa induces an accumulation error $\epsilon \approx 2^{-7} \approx 7.8 \times 10^{-3}$ per step. Over a 262,144 token context window, recursive rounding errors cause exponential divergence in hidden state norms, resulting in catastrophic gradient overflow ($\text{NaN}$) during backward passes and total loss of retrieval capabilities during forward inference.

**WHEN TO APPLY**:
Apply to any model mixing linear attention, Mamba/SSM operators, or RWKV-like recurrences with Transformer layers handling contexts $> 32\text{k}$ tokens.

**VERIFIED IMPLEMENTATION PATTERN**:
```python
import torch
import torch.nn as nn
import torch.nn.functional as F

class NumericallyStableLinearAttention(nn.Module):
    def __init__(self, d_model: int, num_k_heads: int, num_v_heads: int, head_dim: int, conv_kernel: int = 4):
        super().__init__()
        self.num_k_heads = num_k_heads
        self.num_v_heads = num_v_heads
        self.head_dim = head_dim
        self.conv_kernel = conv_kernel
        
        self.q_proj = nn.Linear(d_model, num_k_heads * head_dim, bias=False)
        self.k_proj = nn.Linear(d_model, num_k_heads * head_dim, bias=False)
        self.v_proj = nn.Linear(d_model, num_v_heads * head_dim, bias=False)
        self.out_gate = nn.Linear(d_model, num_v_heads * head_dim, bias=False)
        self.conv1d = nn.Conv1d(
            in_channels=num_v_heads * head_dim,
            out_channels=num_v_heads * head_dim,
            kernel_size=conv_kernel,
            groups=num_v_heads * head_dim,
            padding=conv_kernel - 1
        )
        self.out_proj = nn.Linear(num_v_heads * head_dim, d_model, bias=False)

    def forward(self, x: torch.Tensor, state: torch.Tensor | None = None) -> tuple[torch.Tensor, torch.Tensor]:
        # x is bfloat16: [Batch, SeqLen, Dim]
        B, L, _ = x.shape
        
        # Projections in native parameter precision (bfloat16)
        q = self.q_proj(x).view(B, L, self.num_k_heads, self.head_dim)
        k = self.k_proj(x).view(B, L, self.num_k_heads, self.head_dim)
        v = self.v_proj(x).view(B, L, self.num_v_heads, self.head_dim)
        gate = torch.sigmoid(self.out_gate(x))

        # UPCAST CRITICAL BOUNDARY: SSM Recurrence MUST execute in float32
        v_conv = v.permute(0, 2, 1) # [B, C, L]
        v_conv = self.conv1d(v_conv)[:, :, :L].permute(0, 2, 1) # causal trim

## Quality Gate Validation Dimensions
```json
{
  "validator_version": "0.1.0",
  "validated_at": "2026-12-05T09:28:35.929Z",
  "decision": "REJECT",
  "decision_reason": "Rejected fail-closed: MISSING_SOURCE_URI: Knowledge has no source URL or locator; NO_EVIDENCE_RECORDS: Knowledge item has zero associated evidence records",
  "recommended_action": "REJECT_FAIL_CLOSED",
  "confidence_score": 0,
  "confidence_justification": "Evaluated across 7 dimensions (Score: 0%). Source=FAIL (UNTRUSTED_EXTERNAL), Evidence=WARN (0 effective sources), Correctness=PASS, Reusability=PASS, Completeness=PASS, Freshness=WARN, Conflict=PASS.",
  "item": {
    "id": "cand-1796462915929",
    "title": "Precision Isolation for Hybrid SSM-Transformer State Accumulation",
    "category": "ENGINEERING_PATTERN",
    "domain": "ARCHITECTURE",
    "source_id": "hf-apple-lensvlm-9b-learnings",
    "source_uri": "",
    "source_version": "HEAD",
    "content_hash": "77e972b1f304c91fb493b6a1adaa4b40194c5e5943dcf10189b2161a19630d01"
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
        "Harvested/verified timestamp recorded: 2026-12-05T09:28:35.930Z"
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
  "auth_token": "793e1bab2ec78f921cbc3c875cc8e1086bbd1e84b5996c43e51433862966d602"
}
```

## Remediation Checklist to Enable Promotion
- [ ] Verify empirical reproducibility on isolated sandbox fixture.
- [ ] Add missing implementation code block or negative constraint.
- [ ] Authorize human signature token if targeting Core laws or Domain M.
