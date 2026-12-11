# Candidate Directive: [CD-8EXF] Multi-Token Prediction (MTP) Speculative Draft Quantization Boundary

<!-- PROVENANCE_START
{
  "source_repository": "hf-autotrust-glm5.3-flash-e224-dgx-spark-learnings",
  "source_url": "unknown",
  "source_version": "HEAD",
  "license": "Open-Source",
  "timestamp": "2026-12-11T09:27:20.051Z",
  "ai_provider": "universal-multi-artifact-distributor",
  "generator_version": "2.0.0-universal",
  "learning_id": "LEARN-EVO-hf-autotrust-glm5.3-flash-e224-dgx-spark-learnings",
  "canonical_classification": "candidate_directive"
}
PROVENANCE_END -->
> **Provenance**: Harvested from [hf-autotrust-glm5.3-flash-e224-dgx-spark-learnings](unknown) (Revision: `HEAD`).  
> **License**: Open-Source | **Timestamp**: `2026-12-11T09:27:20.051Z`  
> **Learning ID**: `LEARN-EVO-hf-autotrust-glm5.3-flash-e224-dgx-spark-learnings`


## Lifecycle Status
- **Current Status**: `QUARANTINED_REJECT`
- **Rejection / Holding Reason**: Rejected fail-closed: MISSING_SOURCE_URI: Knowledge has no source URL or locator; NO_EVIDENCE_RECORDS: Knowledge item has zero associated evidence records
- **Retry Eligibility**: `YES`
- **Candidate Domain**: Domain G

## Original Learning Payload (100% Preserved)
**RULE**: When implementing speculative decoding drafts via decoupled Multi-Token Prediction (MTP) layers with weight quantization (such as NVFP4 or FP8), the draft engine MUST preserve unquantized high-precision norms (BF16/FP32 RMSNorm) and preserve shared attention compression indexers (`index_share_for_mtp_iteration: true`). The draft head projections MUST NOT re-index or discard the main model's key-value latent representations.

**WHY**: Discarding or re-computing the sparse indexer for the speculative token prediction incurs duplicate MLA $O(N)$ memory bandwidth passes. If RMSNorm weights are converted to NVFP4, numerical drift in the feature scaling collapses the speculative acceptance rate from ~70% down to under 15%, nullifying all speculative speedup and degrading decoding latency beyond non-speculative baseline generation.

**WHEN TO APPLY**: Speculative decoding engines deploying architectural Multi-Token Prediction heads (e.g., GLM-5 Next, DeepSeek MTP) running on mixed precision hardware (Blackwell NVFP4 with FP8 KV caches).

**VERIFIED IMPLEMENTATION PATTERN**:
```python
import torch
import torch.nn as nn

class MTPBlockSpeculativeLayer(nn.Module):
    def __init__(
        self,
        hidden_size: int = 4096,
        vocab_size: int = 154880,
        kv_lora_rank: int = 512,
        use_nvfp4_projections: bool = True,
    ) -> None:
        super().__init__()
        # Norms MUST remain in FP32/BF16 to prevent speculative verification drift
        self.pre_mtp_norm = nn.RMSNorm(hidden_size, eps=1e-6)
        
        # Shared projection matrices can be FP4 if quantized with per-tensor scales
        # Here represented with explicit weight preservation contract
        self.mtp_proj = nn.Linear(hidden_size * 2, hidden_size, bias=False)
        self.lm_head = nn.Linear(hidden_size, vocab_size, bias=False)

    def forward(
        self,
        current_hidden: torch.Tensor,
        speculative_hidden: torch.Tensor,
        shared_indexer_kv: torch.Tensor,  # Passed from primary base model
    ) -> torch.Tensor:
        # Assert invariant: hidden representations are aligned
        assert current_hidden.shape == speculative_hidden.shape
        
        # Concat context with current token state
        fused = torch.cat([current_hidden, speculative_hidden], dim=-1)
        projected = self.mtp_proj(fused)
        
        # High precision normalization boundary
        normed = self.pre_mtp_norm(projected.to(torch.bfloat16))
        
        # Prediction of token n + 1
        logits = self.lm_head(normed)
        return logits
```

## Quality Gate Validation Dimensions
```json
{
  "validator_version": "0.1.0",
  "validated_at": "2026-12-11T09:27:20.211Z",
  "decision": "REJECT",
  "decision_reason": "Rejected fail-closed: MISSING_SOURCE_URI: Knowledge has no source URL or locator; NO_EVIDENCE_RECORDS: Knowledge item has zero associated evidence records",
  "recommended_action": "REJECT_FAIL_CLOSED",
  "confidence_score": 0,
  "confidence_justification": "Evaluated across 7 dimensions (Score: 0%). Source=FAIL (UNTRUSTED_EXTERNAL), Evidence=WARN (0 effective sources), Correctness=PASS, Reusability=PASS, Completeness=PASS, Freshness=WARN, Conflict=PASS.",
  "item": {
    "id": "cand-1796981240211",
    "title": "Multi-Token Prediction (MTP) Speculative Draft Quantization Boundary",
    "category": "ENGINEERING_PATTERN",
    "domain": "ARCHITECTURE",
    "source_id": "hf-autotrust-glm5.3-flash-e224-dgx-spark-learnings",
    "source_uri": "",
    "source_version": "HEAD",
    "content_hash": "f014c166352aed7618279ea9a16e5db1ea7752c5309d715c2f167076587d42a1"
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
        "Expresses generalized engineering invariants (4 architectural markers)",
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
        "Harvested/verified timestamp recorded: 2026-12-11T09:27:20.211Z"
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
  "auth_token": "476495847e866bf3a5343dd17ce880a8c7d3f2c6546520168af5efd367e6ed62"
}
```

## Remediation Checklist to Enable Promotion
- [ ] Verify empirical reproducibility on isolated sandbox fixture.
- [ ] Add missing implementation code block or negative constraint.
- [ ] Authorize human signature token if targeting Core laws or Domain M.
