# Candidate Directive: [CD-GT3W] Invariant Boundary Enforcement for Hybrid Sparse-Dense MoE Routing

<!-- PROVENANCE_START
{
  "source_repository": "hf-meituan-longcat-longcat-2.5-learnings",
  "source_url": "unknown",
  "source_version": "HEAD",
  "license": "Open-Source",
  "timestamp": "2026-12-31T12:27:14.182Z",
  "ai_provider": "universal-multi-artifact-distributor",
  "generator_version": "2.0.0-universal",
  "learning_id": "LEARN-EVO-hf-meituan-longcat-longcat-2.5-learnings",
  "canonical_classification": "candidate_directive"
}
PROVENANCE_END -->
> **Provenance**: Harvested from [hf-meituan-longcat-longcat-2.5-learnings](unknown) (Revision: `HEAD`).  
> **License**: Open-Source | **Timestamp**: `2026-12-31T12:27:14.182Z`  
> **Learning ID**: `LEARN-EVO-hf-meituan-longcat-longcat-2.5-learnings`


## Lifecycle Status
- **Current Status**: `QUARANTINED_REJECT`
- **Rejection / Holding Reason**: Rejected fail-closed: MISSING_SOURCE_URI: Knowledge has no source URL or locator; NO_EVIDENCE_RECORDS: Knowledge item has zero associated evidence records
- **Retry Eligibility**: `YES`
- **Candidate Domain**: Domain G

## Original Learning Payload (100% Preserved)
**RULE**:
When implementing high-expert-count Mixture-of-Experts routing ($N \ge 256$, Top-$K \ge 8$) with dynamic token batching, implementations MUST apply dynamic kernel switching at a predefined token count threshold and MUST enforce numerical gating normalization using fp32 precision prior to top-$k$ routing to prevent catastrophic expert starvation or NaN propagation.

**WHY**:
In large-scale MoE topologies (such as LongCat's 768 experts), token dispatch across distributed nodes suffers severe GPU warp divergence when sequence lengths are short (decode phase) vs long (prefill phase). If top-$k$ Softmax is computed in half-precision (fp16/bf16), the extreme negative logit values produced by hundreds of inactive experts cause underflow to zero, leading to uniform zero distributions, NaN gradients during backward passes, and silent expert collapse.

**WHEN TO APPLY**:
Apply in any distributed transformer runtime (PyTorch/CUDA/Triton/vLLM) implementing fine-grained MoE layers where expert count exceeds 64 and total activation budget utilizes sparse gating.

**VERIFIED IMPLEMENTATION PATTERN**:
```python
import torch
import torch.nn as nn
import torch.nn.functional as F

class DeepSeekStyleMoEGate(nn.Module):
    def __init__(
        self,
        hidden_dim: int,
        num_experts: int,
        top_k: int,
        routed_scaling_factor: float = 9.0,
        switch_token_threshold: int = 1024
    ):
        super().__init__()
        self.num_experts = num_experts
        self.top_k = top_k
        self.scaling_factor = routed_scaling_factor
        self.switch_threshold = switch_token_threshold
        self.gate_linear = nn.Linear(hidden_dim, num_experts, bias=False)

    def forward(self, x: torch.Tensor) -> tuple[torch.Tensor, torch.Tensor, bool]:
        """
        x: [batch_size * seq_len, hidden_dim]
        Returns:
            weights: [N, top_k] normalized dispatch weights
            indices: [N, top_k] selected expert IDs
            use_grouped_gemm: boolean switch for optimal execution path
        """
        num_tokens, _ = x.shape
        use_grouped_gemm = num_tokens >= self.switch_threshold

        # Invariant 1: Upcast to FP32 before gating softmax to prevent underflow
        logits = self.gate_linear(x.float())
        
        # Invariant 2: Top-K selection on raw logits
        topk_logits, topk_indices = torch.topk(logits, self.top_k, dim=-1)
        
        # Invariant 3: Re-normalize Top-K logits via Softmax in FP32

## Quality Gate Validation Dimensions
```json
{
  "validator_version": "0.1.0",
  "validated_at": "2026-12-31T12:27:14.392Z",
  "decision": "REJECT",
  "decision_reason": "Rejected fail-closed: MISSING_SOURCE_URI: Knowledge has no source URL or locator; NO_EVIDENCE_RECORDS: Knowledge item has zero associated evidence records",
  "recommended_action": "REJECT_FAIL_CLOSED",
  "confidence_score": 0,
  "confidence_justification": "Evaluated across 7 dimensions (Score: 0%). Source=FAIL (UNTRUSTED_EXTERNAL), Evidence=WARN (0 effective sources), Correctness=PASS, Reusability=PASS, Completeness=PASS, Freshness=WARN, Conflict=PASS.",
  "item": {
    "id": "cand-1798720034392",
    "title": "Invariant Boundary Enforcement for Hybrid Sparse-Dense MoE Routing",
    "category": "ENGINEERING_PATTERN",
    "domain": "ARCHITECTURE",
    "source_id": "hf-meituan-longcat-longcat-2.5-learnings",
    "source_uri": "",
    "source_version": "HEAD",
    "content_hash": "369fd19b655c6daa40f4939e05a3c9e99784e99a325ea0a3eea3ce94ab0ddff7"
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
        "Harvested/verified timestamp recorded: 2026-12-31T12:27:14.393Z"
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
  "auth_token": "dc05097d181b2441b35095aa841b30d25ae4b5fd684f78f2be3452181e712172"
}
```

## Remediation Checklist to Enable Promotion
- [ ] Verify empirical reproducibility on isolated sandbox fixture.
- [ ] Add missing implementation code block or negative constraint.
- [ ] Authorize human signature token if targeting Core laws or Domain M.
