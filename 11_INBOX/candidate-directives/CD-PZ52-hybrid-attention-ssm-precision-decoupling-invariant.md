# Candidate Directive: [CD-PZ52] Hybrid Attention-SSM Precision Decoupling Invariant

<!-- PROVENANCE_START
{
  "source_repository": "hf-cloudflare-clairic-learnings",
  "source_url": "unknown",
  "source_version": "HEAD",
  "license": "Open-Source",
  "timestamp": "2026-12-09T09:09:39.348Z",
  "ai_provider": "universal-multi-artifact-distributor",
  "generator_version": "2.0.0-universal",
  "learning_id": "LEARN-EVO-hf-cloudflare-clairic-learnings",
  "canonical_classification": "candidate_directive"
}
PROVENANCE_END -->
> **Provenance**: Harvested from [hf-cloudflare-clairic-learnings](unknown) (Revision: `HEAD`).  
> **License**: Open-Source | **Timestamp**: `2026-12-09T09:09:39.348Z`  
> **Learning ID**: `LEARN-EVO-hf-cloudflare-clairic-learnings`


## Lifecycle Status
- **Current Status**: `QUARANTINED_REJECT`
- **Rejection / Holding Reason**: Rejected fail-closed: MISSING_SOURCE_URI: Knowledge has no source URL or locator; NO_EVIDENCE_RECORDS: Knowledge item has zero associated evidence records
- **Retry Eligibility**: `YES`
- **Candidate Domain**: Domain K

## Original Learning Payload (100% Preserved)
**RULE**:
In models utilizing hybrid recurrence/linear-attention and self-attention layers (e.g., Mamba-2/Qwen3.5 linear attention with `bfloat16` weights), the recurrent hidden states and convolution buffers MUST be maintained and accumulated in `float32` precision (`mamba_ssm_dtype: float32`), while projections and KV-cache blocks operate in `bfloat16`. The runtime MUST NOT downcast the recurrent state $h_t = A h_{t-1} + B x_t$ to `bfloat16` during sequence decoding.

**WHY**:
`bfloat16` possesses only 7 bits of mantissa (identical to `fp16` dynamic range but with lower precision). Autoregressive linear-attention recurrence computes continuous state updates over context sequences up to 262,144 tokens. Truncating SSM state accumulation to `bfloat16` causes catastrophic numerical drift, floating-point denormalization, and exploding/vanishing hidden state vectors after as few as 2,048 prefill steps, resulting in silent NaN generation during subsequent GQA full-attention projections.

**WHEN TO APPLY**:
Any deployment, quantization pipeline (AWQ, GPTQ, GGUF), or custom CUDA kernel executing hybrid State-Space Models (SSM) or Linear Attention architectures with sequence contexts exceeding 1,024 tokens.

**VERIFIED IMPLEMENTATION PATTERN**:
```python
import torch
import torch.nn as nn

class LinearAttentionSSMStep(nn.Module):
    def __init__(self, hidden_dim: int, state_dim: int, conv_dim: int):
        super().__init__()
        self.conv_dim = conv_dim
        self.conv1d = nn.Conv1d(
            in_channels=hidden_dim,
            out_channels=hidden_dim,
            kernel_size=conv_dim,
            groups=hidden_dim,
            bias=True,
            dtype=torch.bfloat16
        )
        self.ssm_a = nn.Parameter(torch.randn(hidden_dim, state_dim, dtype=torch.float32))

    def forward(
        self,
        x_bf16: torch.Tensor,              # [Batch, 1, Hidden] in BF16
        conv_state_bf16: torch.Tensor,     # [Batch, Hidden, Conv_Dim] in BF16
        ssm_state_fp32: torch.Tensor,      # [Batch, Hidden, State_Dim] in FP32 (MANDATORY)
        dt_fp32: torch.Tensor,             # Discretization delta in FP32
        b_bf16: torch.Tensor               # Input projection matrix in BF16
    ) -> tuple[torch.Tensor, torch.Tensor, torch.Tensor]:
        
        # 1. State buffer shift for 1D convolution
        conv_state_bf16 = torch.cat([conv_state_bf16[:, :, 1:], x_bf16.transpose(1, 2)], dim=-1)
        conv_out_bf16 = self.conv1d(conv_state_bf16)
        
        # 2. Transition parameters to FP32 for numerically stable accumulation
        u_fp32 = conv_out_bf16.squeeze(-1).to(torch.float32)
        b_fp32 = b_bf16.to(torch.float32)
        
        # 3. Discretized state update strictly in FP32
        # h_{t} = exp(A * dt) * h_{t-1} + dt * B * u
        a_discrete_fp32 = torch.exp(self.ssm_a * dt_fp32)
        next_ssm_state_fp32 = (a_discrete_fp32 * ssm_state_fp32) + (dt_fp32 * b_fp32 * u_fp32.unsqueeze(-1))

## Quality Gate Validation Dimensions
```json
{
  "validator_version": "0.1.0",
  "validated_at": "2026-12-09T09:09:39.493Z",
  "decision": "REJECT",
  "decision_reason": "Rejected fail-closed: MISSING_SOURCE_URI: Knowledge has no source URL or locator; NO_EVIDENCE_RECORDS: Knowledge item has zero associated evidence records",
  "recommended_action": "REJECT_FAIL_CLOSED",
  "confidence_score": 0,
  "confidence_justification": "Evaluated across 7 dimensions (Score: 0%). Source=FAIL (UNTRUSTED_EXTERNAL), Evidence=WARN (0 effective sources), Correctness=PASS, Reusability=PASS, Completeness=PASS, Freshness=WARN, Conflict=PASS.",
  "item": {
    "id": "cand-1796807379493",
    "title": "Hybrid Attention-SSM Precision Decoupling Invariant",
    "category": "ENGINEERING_PATTERN",
    "domain": "ARCHITECTURE",
    "source_id": "hf-cloudflare-clairic-learnings",
    "source_uri": "",
    "source_version": "HEAD",
    "content_hash": "772d9a68f965975e3d47c2184c6b95984631df81ea63ea4f8b6538f917dff46e"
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
        "Harvested/verified timestamp recorded: 2026-12-09T09:09:39.493Z"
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
  "auth_token": "833fdd098b19cb9b33740279110cd37fec748324dd9dc4eaf45c5759a8681288"
}
```

## Remediation Checklist to Enable Promotion
- [ ] Verify empirical reproducibility on isolated sandbox fixture.
- [ ] Add missing implementation code block or negative constraint.
- [ ] Authorize human signature token if targeting Core laws or Domain M.
