# Candidate Directive: [CD-J8AP] Guard Float16 KV-Cache Dynamic Range and Scaling Underflow

<!-- PROVENANCE_START
{
  "source_repository": "hf-meta-llama-llama-2-7b-chat-hf-learnings",
  "source_url": "unknown",
  "source_version": "HEAD",
  "license": "Open-Source",
  "timestamp": "2026-12-24T10:39:26.964Z",
  "ai_provider": "universal-multi-artifact-distributor",
  "generator_version": "2.0.0-universal",
  "learning_id": "LEARN-EVO-hf-meta-llama-llama-2-7b-chat-hf-learnings",
  "canonical_classification": "candidate_directive"
}
PROVENANCE_END -->
> **Provenance**: Harvested from [hf-meta-llama-llama-2-7b-chat-hf-learnings](unknown) (Revision: `HEAD`).  
> **License**: Open-Source | **Timestamp**: `2026-12-24T10:39:26.964Z`  
> **Learning ID**: `LEARN-EVO-hf-meta-llama-llama-2-7b-chat-hf-learnings`


## Lifecycle Status
- **Current Status**: `QUARANTINED_REJECT`
- **Rejection / Holding Reason**: Rejected fail-closed: MISSING_SOURCE_URI: Knowledge has no source URL or locator; NO_EVIDENCE_RECORDS: Knowledge item has zero associated evidence records
- **Retry Eligibility**: `YES`
- **Candidate Domain**: Domain F

## Original Learning Payload (100% Preserved)
**RULE**:
When running rotary position embeddings (RoPE) and causal self-attention in half-precision (Float16) across sequences approaching or exceeding 2,048 tokens, the system MUST compute positional inverse frequencies (`inv_freq`) and attention score exponentials in `float32` before casting back to `float16` or `bfloat16`.

**WHY**:
In standard IEEE 754 Float16, the exponent range is restricted ($2^{-14}$ to $2^{15}$). When computing RoPE frequencies $\theta_i = \text{base}^{-2(i-1)/d}$ where $\text{base} = 10000$ and $d = 128$, the smallest components scale down to $10000^{-126/128} \approx 0.0001$. When calculating query-key dot products:
$$\text{Score} = \frac{Q K^T}{\sqrt{d_k}}$$
At sequence offsets beyond 2048, accumulative operations in pure `float16` suffer catastrophic underflow or numerical saturation (producing `NaN` / `Inf`), triggering complete attention collapse and outputting repetitive garbage strings or empty streams.

**WHEN TO APPLY**:
Custom RoPE implementations, attention kernels, tensor-parallel inference runtimes (e.g., vLLM, TensorRT-LLM, custom PyTorch engines).

**VERIFIED IMPLEMENTATION PATTERN**:
```python
import torch

class SafeLlamaRotaryEmbedding(torch.nn.Module):
    def __init__(self, dim: int, max_position_embeddings: int = 4096, base: float = 10000.0):
        super().__init__()
        self.dim = dim
        self.max_position_embeddings = max_position_embeddings
        self.base = base
        # INVARIANT: Compute inv_freq in float32 regardless of model default dtype
        inv_freq = 1.0 / (self.base ** (torch.arange(0, self.dim, 2, dtype=torch.float32) / self.dim))
        self.register_buffer("inv_freq", inv_freq, persistent=False)

    @torch.no_grad()
    def forward(self, x: torch.Tensor, seq_len: int) -> tuple[torch.Tensor, torch.Tensor]:
        # x: [batch, num_heads, seq_len, head_dim]
        # Generate position IDs dynamically matching current sequence length
        t = torch.arange(seq_len, device=x.device, dtype=torch.float32)
        
        # Outer product executed in float32 to prevent half-precision underflow
        freqs = torch.outer(t, self.inv_freq.to(x.device))
        
        # Concatenate for full head dimension
        emb = torch.cat((freqs, freqs), dim=-1)
        cos = emb.cos().to(x.dtype)
        sin = emb.sin().to(x.dtype)
        return cos, sin

def apply_rotary_pos_emb(q: torch.Tensor, k: torch.Tensor, cos: torch.Tensor, sin: torch.Tensor):
    # Enforce safe casting and broad-cast matching
    cos = cos.unsqueeze(0).unsqueeze(1) # [1, 1, seq_len, head_dim]
    sin = sin.unsqueeze(0).unsqueeze(1) # [1, 1, seq_len, head_dim]
    
    def rotate_half(tensor: torch.Tensor) -> torch.Tensor:
        x1 = tensor[..., :tensor.shape[-1] // 2]
        x2 = tensor[..., tensor.shape[-1] // 2:]
        return torch.cat((-x2, x1), dim=-1)

## Quality Gate Validation Dimensions
```json
{
  "validator_version": "0.1.0",
  "validated_at": "2026-12-24T10:39:27.169Z",
  "decision": "REJECT",
  "decision_reason": "Rejected fail-closed: MISSING_SOURCE_URI: Knowledge has no source URL or locator; NO_EVIDENCE_RECORDS: Knowledge item has zero associated evidence records",
  "recommended_action": "REJECT_FAIL_CLOSED",
  "confidence_score": 0,
  "confidence_justification": "Evaluated across 7 dimensions (Score: 0%). Source=FAIL (UNTRUSTED_EXTERNAL), Evidence=WARN (0 effective sources), Correctness=PASS, Reusability=PASS, Completeness=PASS, Freshness=WARN, Conflict=PASS.",
  "item": {
    "id": "cand-1798108767169",
    "title": "Guard Float16 KV-Cache Dynamic Range and Scaling Underflow",
    "category": "ENGINEERING_PATTERN",
    "domain": "ARCHITECTURE",
    "source_id": "hf-meta-llama-llama-2-7b-chat-hf-learnings",
    "source_uri": "",
    "source_version": "HEAD",
    "content_hash": "e7d0bb1365af5be92ace336b4a4ae799d1ea11714621fe7547d8f5d1b3705964"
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
        "Harvested/verified timestamp recorded: 2026-12-24T10:39:27.169Z"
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
  "auth_token": "c5ee2c7d73a49970514eb107b7f6e046cff1c97b0f258793d7e1078d8b8f916a"
}
```

## Remediation Checklist to Enable Promotion
- [ ] Verify empirical reproducibility on isolated sandbox fixture.
- [ ] Add missing implementation code block or negative constraint.
- [ ] Authorize human signature token if targeting Core laws or Domain M.
