# Candidate Directive: [CD-3ZWX] Strict FP32 Final Logit Upcast Boundary

<!-- PROVENANCE_START
{
  "source_repository": "hf-tencent-hy4.1-flash-learnings",
  "source_url": "unknown",
  "source_version": "HEAD",
  "license": "Open-Source",
  "timestamp": "2026-12-24T11:23:35.494Z",
  "ai_provider": "universal-multi-artifact-distributor",
  "generator_version": "2.0.0-universal",
  "learning_id": "LEARN-EVO-hf-tencent-hy4.1-flash-learnings",
  "canonical_classification": "candidate_directive"
}
PROVENANCE_END -->
> **Provenance**: Harvested from [hf-tencent-hy4.1-flash-learnings](unknown) (Revision: `HEAD`).  
> **License**: Open-Source | **Timestamp**: `2026-12-24T11:23:35.494Z`  
> **Learning ID**: `LEARN-EVO-hf-tencent-hy4.1-flash-learnings`


## Lifecycle Status
- **Current Status**: `QUARANTINED_REJECT`
- **Rejection / Holding Reason**: Rejected fail-closed: MISSING_SOURCE_URI: Knowledge has no source URL or locator; NO_EVIDENCE_RECORDS: Knowledge item has zero associated evidence records
- **Retry Eligibility**: `YES`
- **Candidate Domain**: Domain G

## Original Learning Payload (100% Preserved)
**RULE**:
In models utilizing low-precision activations (`bfloat16` or `float8_e4m3fn`) with vocabulary sizes exceeding 100,000 tokens, the projection from hidden state to output logits (`lm_head`) and subsequent temperature/softmax calculations MUST execute in explicit 32-bit floating-point (`torch.float32`). Low-precision tensors MUST NOT enter the softmax temperature scaling denominator directly.

**WHY**:
In `bfloat16`, the smallest representable subnormal delta around typical logit magnitudes (logits between 15.0 and 35.0) has an epsilon of $\sim 0.125$ to $0.25$. When evaluating a 120,000+ vocabulary distribution with sampling temperature $T \le 0.7$, accumulating exponents $\sum \exp(z_i / T)$ in `bfloat16` leads to severe catastrophic cancellation and underflow of long-tail tokens to exact zeros. This corrupts entropy calculation, distills noise into greedy decoding, and generates invalid repetitions.

**WHEN TO APPLY**:
All language models configured with vocabulary size $>64,000$ or running under low-precision (`bfloat16`/`fp8`) inference engines (vLLM, SGLang, HuggingFace Transformers).

**VERIFIED IMPLEMENTATION PATTERN**:
```python
import torch
import torch.nn as nn
import torch.nn.functional as F

class UpcastLMHead(nn.Module):
    def __init__(self, hidden_dim: int, vocab_size: int, enable_lm_head_fp32: bool = True):
        super().__init__()
        self.weight = nn.Parameter(torch.empty(vocab_size, hidden_dim, dtype=torch.bfloat16))
        self.enable_fp32 = enable_lm_head_fp32

    def forward(self, hidden_states: torch.Tensor, temperature: float = 1.0) -> torch.Tensor:
        # hidden_states: [B, S, hidden_dim] in bfloat16
        if self.enable_fp32:
            # Cast inputs explicitly to FP32 prior to GEMM accumulation or immediately after
            w_fp32 = self.weight.to(torch.float32)
            h_fp32 = hidden_states.to(torch.float32)
            logits = F.linear(h_fp32, w_fp32)
            scaled_logits = logits / max(temperature, 1e-5)
            return scaled_logits # Clean FP32 output for numerically safe cross-entropy or softmax
        else:
            logits = F.linear(hidden_states, self.weight)
            return logits / temperature
```

**NEGATIVE CONSTRAINT**:
```python
# ANTI-PATTERN: Leaving logits and temperature division in bfloat16
def unsafe_compute_probs(hidden_states, lm_head_weight, temperature=0.7):
    # hidden_states: bfloat16, weight: bfloat16
    logits = torch.matmul(hidden_states, lm_head_weight.t()) # bfloat16 logits
    # Catastrophic truncation: values < -65.5 underflow to 0.0 in bfloat16 exp
    scaled = logits / temperature 
    probs = torch.softmax(scaled, dim=-1) # Loss of probability mass on long-tail tokens
    return probs
```

**VERIFICATION METHOD**:
Verify that the output dtype of `lm_head` matches `torch.float32` despite the backbone being in `bfloat16`:

## Quality Gate Validation Dimensions
```json
{
  "validator_version": "0.1.0",
  "validated_at": "2026-12-24T11:23:35.697Z",
  "decision": "REJECT",
  "decision_reason": "Rejected fail-closed: MISSING_SOURCE_URI: Knowledge has no source URL or locator; NO_EVIDENCE_RECORDS: Knowledge item has zero associated evidence records",
  "recommended_action": "REJECT_FAIL_CLOSED",
  "confidence_score": 0,
  "confidence_justification": "Evaluated across 7 dimensions (Score: 0%). Source=FAIL (UNTRUSTED_EXTERNAL), Evidence=WARN (0 effective sources), Correctness=PASS, Reusability=PASS, Completeness=PASS, Freshness=WARN, Conflict=PASS.",
  "item": {
    "id": "cand-1798111415697",
    "title": "Strict FP32 Final Logit Upcast Boundary",
    "category": "ENGINEERING_PATTERN",
    "domain": "ARCHITECTURE",
    "source_id": "hf-tencent-hy4.1-flash-learnings",
    "source_uri": "",
    "source_version": "HEAD",
    "content_hash": "2f7905fc4b1a375bff390854f118de3ada114fd79314388d840719066ccd551e"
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
        "Harvested/verified timestamp recorded: 2026-12-24T11:23:35.697Z"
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
  "auth_token": "7a07b159c847ddd86245da8b239a5320bcc9fa3bfed001b50e948ce6471a8806"
}
```

## Remediation Checklist to Enable Promotion
- [ ] Verify empirical reproducibility on isolated sandbox fixture.
- [ ] Add missing implementation code block or negative constraint.
- [ ] Authorize human signature token if targeting Core laws or Domain M.
