# Candidate Directive: [CD-N57H] Invariant Dual Logit Capping in Custom Attention and Inference Kernels

<!-- PROVENANCE_START
{
  "source_repository": "hf-google-medgemma-2-e4b-it-learnings",
  "source_url": "unknown",
  "source_version": "HEAD",
  "license": "Open-Source",
  "timestamp": "2026-12-09T09:35:26.807Z",
  "ai_provider": "universal-multi-artifact-distributor",
  "generator_version": "2.0.0-universal",
  "learning_id": "LEARN-EVO-hf-google-medgemma-2-e4b-it-learnings",
  "canonical_classification": "candidate_directive"
}
PROVENANCE_END -->
> **Provenance**: Harvested from [hf-google-medgemma-2-e4b-it-learnings](unknown) (Revision: `HEAD`).  
> **License**: Open-Source | **Timestamp**: `2026-12-09T09:35:26.807Z`  
> **Learning ID**: `LEARN-EVO-hf-google-medgemma-2-e4b-it-learnings`


## Lifecycle Status
- **Current Status**: `QUARANTINED_REJECT`
- **Rejection / Holding Reason**: Rejected fail-closed: MISSING_SOURCE_URI: Knowledge has no source URL or locator; NO_EVIDENCE_RECORDS: Knowledge item has zero associated evidence records
- **Retry Eligibility**: `YES`
- **Candidate Domain**: Domain K

## Original Learning Payload (100% Preserved)
**RULE**:
When implementing or serving Gemma-2 derived models (including MedGemma architectures), inference engines and custom kernel dispatchers MUST evaluate both intermediate attention logit soft-capping and final projection logit soft-capping via hyperbolic tangent bounding. Inference runtimes MUST NOT bypass these caps even when optimizing with FlashAttention or vLLM kernel fusions.

**WHY**:
Bypassing soft-capping alters the probability distribution of top-ranked tokens, inducing mathematical divergence from training checkpoints. In medical domains, uncapped logits cause high-entropy confidence spikes on rare pharmaceutical compounds, resulting in severe clinical hallucinations and catastrophic numerical overflow in FP16/BF16 accumulation buffers.

**WHEN TO APPLY**:
Applies to all deployment runtimes (vLLM, TensorRT-LLM, llama.cpp, custom PyTorch engines) compiling Gemma-2 architecture checkpoints containing `attn_logit_softcapping` and `final_logit_softcapping` attributes in `config.json`.

**VERIFIED IMPLEMENTATION PATTERN**:
```python
import torch
import torch.nn as nn
import torch.nn.functional as F

class Gemma2SoftCappedAttention(nn.Module):
    def __init__(self, d_model: int, num_heads: int, head_dim: int, attn_cap: float = 50.0):
        super().__init__()
        self.num_heads = num_heads
        self.head_dim = head_dim
        self.attn_cap = attn_cap
        self.scale = 1.0 / (head_dim ** 0.5)

    def forward(
        self,
        q: torch.Tensor, # [batch, heads, seq_len_q, head_dim]
        k: torch.Tensor, # [batch, heads, seq_len_k, head_dim]
        v: torch.Tensor, # [batch, heads, seq_len_k, head_dim]
        mask: torch.Tensor = None
    ) -> torch.Tensor:
        # 1. Compute raw dot-product scores
        scores = torch.matmul(q, k.transpose(-1, -2)) * self.scale
        
        # 2. Invariant soft-capping: cap * tanh(scores / cap)
        if self.attn_cap is not None and self.attn_cap > 0.0:
            scores = scores / self.attn_cap
            scores = torch.tanh(scores)
            scores = scores * self.attn_cap
            
        # 3. Apply causal / sliding window mask
        if mask is not None:
            scores = scores + mask

        # 4. Numerically stable softmax in float32
        probs = F.softmax(scores, dim=-1, dtype=torch.float32).to(v.dtype)
        output = torch.matmul(probs, v)
        return output

class Gemma2OutputHead(nn.Module):

## Quality Gate Validation Dimensions
```json
{
  "validator_version": "0.1.0",
  "validated_at": "2026-12-09T09:35:27.001Z",
  "decision": "REJECT",
  "decision_reason": "Rejected fail-closed: MISSING_SOURCE_URI: Knowledge has no source URL or locator; NO_EVIDENCE_RECORDS: Knowledge item has zero associated evidence records",
  "recommended_action": "REJECT_FAIL_CLOSED",
  "confidence_score": 0,
  "confidence_justification": "Evaluated across 7 dimensions (Score: 0%). Source=FAIL (UNTRUSTED_EXTERNAL), Evidence=WARN (0 effective sources), Correctness=PASS, Reusability=PASS, Completeness=PASS, Freshness=WARN, Conflict=PASS.",
  "item": {
    "id": "cand-1796808927000",
    "title": "Invariant Dual Logit Capping in Custom Attention and Inference Kernels",
    "category": "ENGINEERING_PATTERN",
    "domain": "ARCHITECTURE",
    "source_id": "hf-google-medgemma-2-e4b-it-learnings",
    "source_uri": "",
    "source_version": "HEAD",
    "content_hash": "5d642f38b6e6cbc0a714c6b2deae9fe39d01db13cc59643347f215b4e5212760"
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
        "Harvested/verified timestamp recorded: 2026-12-09T09:35:27.001Z"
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
  "auth_token": "08575024ac381117e1195fc03f7cb1e8cce5ed63c08d8cc812ca9ab24d0aaf60"
}
```

## Remediation Checklist to Enable Promotion
- [ ] Verify empirical reproducibility on isolated sandbox fixture.
- [ ] Add missing implementation code block or negative constraint.
- [ ] Authorize human signature token if targeting Core laws or Domain M.
