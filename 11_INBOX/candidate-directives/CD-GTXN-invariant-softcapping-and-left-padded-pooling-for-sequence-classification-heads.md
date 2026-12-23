# Candidate Directive: [CD-GTXN] Invariant Softcapping and Left-Padded Pooling for Sequence Classification Heads

<!-- PROVENANCE_START
{
  "source_repository": "hf-akhilaaa3-jev-omni-learnings",
  "source_url": "unknown",
  "source_version": "HEAD",
  "license": "Open-Source",
  "timestamp": "2026-12-23T23:25:44.229Z",
  "ai_provider": "universal-multi-artifact-distributor",
  "generator_version": "2.0.0-universal",
  "learning_id": "LEARN-EVO-hf-akhilaaa3-jev-omni-learnings",
  "canonical_classification": "candidate_directive"
}
PROVENANCE_END -->
> **Provenance**: Harvested from [hf-akhilaaa3-jev-omni-learnings](unknown) (Revision: `HEAD`).  
> **License**: Open-Source | **Timestamp**: `2026-12-23T23:25:44.229Z`  
> **Learning ID**: `LEARN-EVO-hf-akhilaaa3-jev-omni-learnings`


## Lifecycle Status
- **Current Status**: `QUARANTINED_REJECT`
- **Rejection / Holding Reason**: Rejected fail-closed: MISSING_SOURCE_URI: Knowledge has no source URL or locator; NO_EVIDENCE_RECORDS: Knowledge item has zero associated evidence records
- **Retry Eligibility**: `YES`
- **Candidate Domain**: Domain K

## Original Learning Payload (100% Preserved)
**RULE**:
When adapting a causal decoder-only transformer with hybrid sliding/global attention for single-forward-pass classification or decision extraction, the runtime pipeline MUST enforce `padding_side = "left"` on tokenization batches and MUST apply logit softcapping ($\text{cap} \le 30.0$) prior to temperature scaling or normalized softmax computation. Autoregressive right-padding is STRICTLY PROHIBITED for non-generative pooled inference.

**WHY**:
In causal attention architectures, causal masking ensures position $i$ only attends to positions $j \le i$. If a batch is padded on the right, the final non-pad token for shorter sequences sits at an arbitrary index $p < T_{\max}$. A standard slice at index $-1$ extracts the representation of a `<pad>` token, which has absorbed invalid positional encodings. Left-padding guarantees that the final token of every sequence in the batch aligns precisely at column $-1$, allowing invariant tensor slicing `hidden_states[:, -1, :]`. Furthermore, without logit softcapping ($30.0 \cdot \tanh(z / 30.0)$), high-magnitude hidden representations from unconstrained 12B parameter backbones produce logits $|z| > 80$, inducing complete catastrophic cancellation in `torch.softmax(z, dim=-1)` under `bfloat16` arithmetic (where the exponent range allows values up to $3.4 \times 10^{38}$, but precision is limited to 7-8 mantissa bits, causing extreme probability polarization).

**WHEN TO APPLY**:
Apply to all causal LLM backbones (Gemma, LLaMA, Qwen, Mistral) repurposed as single-pass discrete decision classifiers, value functions, reward models, or multi-choice evaluators across mixed-modality batches.

**VERIFIED IMPLEMENTATION PATTERN**:
```python
import torch
import torch.nn as nn
import torch.nn.functional as F
from transformers import PreTrainedTokenizerBase

class InvariantCausalDecisionHead(nn.Module):
    """
    Production-grade decision head enforcing left-padding alignment,
    logit softcapping, and bfloat16-safe option probability extraction.
    """
    def __init__(
        self,
        hidden_size: int = 3840,
        max_options: int = 256,
        softcapping_threshold: float = 30.0,
    ) -> None:
        super().__init__()
        self.softcapping_threshold = softcapping_threshold
        self.max_options = max_options
        self.projection = nn.Linear(hidden_size, max_options, bias=False)

    def forward(
        self,
        last_hidden_states: torch.Tensor,
        attention_mask: torch.Tensor,
        num_valid_options: int,
    ) -> torch.Tensor:
        # Invariant 1: Ensure left padding invariant holds.
        # The last sequence element across all batch items MUST be valid tokens.
        assert torch.all(attention_mask[:, -1] == 1), (
            "Invariant Violation: Right padding detected! Tokenizer MUST configure "
            "padding_side='left' to preserve causal pooling integrity at index -1."
        )
        assert 1 < num_valid_options <= self.max_options, (
            f"Option ceiling violated: requested {num_valid_options}, capacity {self.max_options}"
        )

        # Invariant 2: Extract last-token causal embedding

## Quality Gate Validation Dimensions
```json
{
  "validator_version": "0.1.0",
  "validated_at": "2026-12-23T23:25:44.454Z",
  "decision": "REJECT",
  "decision_reason": "Rejected fail-closed: MISSING_SOURCE_URI: Knowledge has no source URL or locator; NO_EVIDENCE_RECORDS: Knowledge item has zero associated evidence records",
  "recommended_action": "REJECT_FAIL_CLOSED",
  "confidence_score": 0,
  "confidence_justification": "Evaluated across 7 dimensions (Score: 0%). Source=FAIL (UNTRUSTED_EXTERNAL), Evidence=WARN (0 effective sources), Correctness=PASS, Reusability=PASS, Completeness=PASS, Freshness=WARN, Conflict=PASS.",
  "item": {
    "id": "cand-1798068344454",
    "title": "Invariant Softcapping and Left-Padded Pooling for Sequence Classification Heads",
    "category": "ENGINEERING_PATTERN",
    "domain": "ARCHITECTURE",
    "source_id": "hf-akhilaaa3-jev-omni-learnings",
    "source_uri": "",
    "source_version": "HEAD",
    "content_hash": "f8dbc95111c6c7272373d336a82fd5263f71d382991b7f9ac409229e27861429"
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
        "Harvested/verified timestamp recorded: 2026-12-23T23:25:44.455Z"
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
  "auth_token": "37be0215f7f49179b9c44900a2845a59ab7245a3098195ca3fe42579b23f2840"
}
```

## Remediation Checklist to Enable Promotion
- [ ] Verify empirical reproducibility on isolated sandbox fixture.
- [ ] Add missing implementation code block or negative constraint.
- [ ] Authorize human signature token if targeting Core laws or Domain M.
