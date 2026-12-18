# Candidate Directive: [CD-APR3] Invariant Dual-Stage Logit Soft-Capping in Attention and Final Projections

<!-- PROVENANCE_START
{
  "source_repository": "hf-google-medgemma-2-e4b-it-learnings",
  "source_url": "unknown",
  "source_version": "HEAD",
  "license": "Open-Source",
  "timestamp": "2026-12-18T08:02:50.281Z",
  "ai_provider": "universal-multi-artifact-distributor",
  "generator_version": "2.0.0-universal",
  "learning_id": "LEARN-EVO-hf-google-medgemma-2-e4b-it-learnings",
  "canonical_classification": "candidate_directive"
}
PROVENANCE_END -->
> **Provenance**: Harvested from [hf-google-medgemma-2-e4b-it-learnings](unknown) (Revision: `HEAD`).  
> **License**: Open-Source | **Timestamp**: `2026-12-18T08:02:50.281Z`  
> **Learning ID**: `LEARN-EVO-hf-google-medgemma-2-e4b-it-learnings`


## Lifecycle Status
- **Current Status**: `QUARANTINED_REJECT`
- **Rejection / Holding Reason**: Rejected fail-closed: MISSING_SOURCE_URI: Knowledge has no source URL or locator; NO_EVIDENCE_RECORDS: Knowledge item has zero associated evidence records
- **Retry Eligibility**: `YES`
- **Candidate Domain**: Domain K

## Original Learning Payload (100% Preserved)
**RULE**:
When serving or fine-tuning Gemma-2-derived architectures, inference runtimes and custom kernels MUST implement hyperbolic tangent soft-capping on both the query-key attention matrix ($C_{\text{attn}} = 50.0$) and the unembedding projection logits ($C_{\text{final}} = 30.0$). Standard scaled dot-product attention (SDPA) or standard cross-entropy without soft-capping MUST NOT be substituted.

**WHY**:
Without logit soft-capping, activations in fp16/bf16 regimes produce extreme numerical ranges in deep layers ($L > 24$), yielding NaN gradients during backpropagation and severe catastrophic token degradation (repetition loops or degenerate token collapse) during inference. Standard FlashAttention kernels that lack the tanh transformation compute incorrect attention weights, leading to clinical hallucination.

**WHEN TO APPLY**:
Applies to all tensor runtimes (PyTorch, JAX, TensorRT-LLM, vLLM, ONNX Runtime) executing Gemma-2 and MedGemma instruction-tuned models with context lengths $N \ge 2048$.

**VERIFIED IMPLEMENTATION PATTERN**:
```python
import torch
import torch.nn as nn
import torch.nn.functional as F

class Gemma2SoftCappedAttention(nn.Module):
    def __init__(self, d_model: int, num_heads: int, head_dim: int, softcap_val: float = 50.0):
        super().__init__()
        self.num_heads = num_heads
        self.head_dim = head_dim
        self.scale = 1.0 / (head_dim ** 0.5)
        self.softcap_val = softcap_val

    def forward(
        self, 
        q: torch.Tensor, 
        k: torch.Tensor, 
        v: torch.Tensor, 
        mask: torch.Tensor | None = None
    ) -> torch.Tensor:
        # q, k, v shape: [Batch, Heads, Seq_Len, Head_Dim]
        scores = torch.matmul(q, k.transpose(-2, -1)) * self.scale
        
        # Soft-cap attention logits: C * tanh(scores / C)
        scores = self.softcap_val * torch.tanh(scores / self.softcap_val)
        
        if mask is not None:
            scores = scores + mask
            
        attn_weights = F.softmax(scores, dim=-1, dtype=torch.float32).to(q.dtype)
        return torch.matmul(attn_weights, v)

def gemma2_final_unembed(hidden_states: torch.Tensor, vocab_weight: torch.Tensor, softcap_val: float = 30.0) -> torch.Tensor:
    # hidden_states: [Batch, Seq_Len, D_Model], vocab_weight: [Vocab_Size, D_Model]
    logits = F.linear(hidden_states, vocab_weight)
    return softcap_val * torch.tanh(logits / softcap_val)
```

**NEGATIVE CONSTRAINT**:

## Quality Gate Validation Dimensions
```json
{
  "validator_version": "0.1.0",
  "validated_at": "2026-12-18T08:02:50.460Z",
  "decision": "REJECT",
  "decision_reason": "Rejected fail-closed: MISSING_SOURCE_URI: Knowledge has no source URL or locator; NO_EVIDENCE_RECORDS: Knowledge item has zero associated evidence records",
  "recommended_action": "REJECT_FAIL_CLOSED",
  "confidence_score": 0,
  "confidence_justification": "Evaluated across 7 dimensions (Score: 0%). Source=FAIL (UNTRUSTED_EXTERNAL), Evidence=WARN (0 effective sources), Correctness=PASS, Reusability=PASS, Completeness=PASS, Freshness=WARN, Conflict=PASS.",
  "item": {
    "id": "cand-1797580970460",
    "title": "Invariant Dual-Stage Logit Soft-Capping in Attention and Final Projections",
    "category": "ENGINEERING_PATTERN",
    "domain": "ARCHITECTURE",
    "source_id": "hf-google-medgemma-2-e4b-it-learnings",
    "source_uri": "",
    "source_version": "HEAD",
    "content_hash": "10a509116cc08be0a90bc392136a4251fd52ff2a3cca76bf775f7491afee308c"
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
      "score": 1,
      "has_rule": true,
      "has_why": true,
      "has_when": true,
      "missing_fields": [],
      "details": [
        "Preserves normative RULE declaration",
        "Preserves technical rationale (WHY)",
        "Preserves operational boundary (WHEN TO APPLY)",
        "Includes explicit negative example / anti-pattern contrast"
      ]
    },
    "freshness": {
      "status": "WARN",
      "score": 1,
      "staleness_risk": "MEDIUM",
      "findings": [],
      "details": [
        "Free of known deprecated runtimes (Python 2, Node < 14, Webpack 1-3, React < 16)",
        "Harvested/verified timestamp recorded: 2026-12-18T08:02:50.461Z"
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
  "auth_token": "52f58f03cb1c75069256f60e071e7c5f2268b936f8e8ce760555d2a02702fe44"
}
```

## Remediation Checklist to Enable Promotion
- [ ] Verify empirical reproducibility on isolated sandbox fixture.
- [ ] Add missing implementation code block or negative constraint.
- [ ] Authorize human signature token if targeting Core laws or Domain M.
