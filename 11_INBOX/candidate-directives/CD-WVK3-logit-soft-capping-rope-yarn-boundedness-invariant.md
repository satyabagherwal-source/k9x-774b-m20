# Candidate Directive: [CD-WVK3] Logit Soft-Capping & RoPE YaRN Boundedness Invariant

<!-- PROVENANCE_START
{
  "source_repository": "hf-ai-sage-gigachat4-37b-a4b-learnings",
  "source_url": "unknown",
  "source_version": "HEAD",
  "license": "Open-Source",
  "timestamp": "2027-01-01T08:15:27.724Z",
  "ai_provider": "universal-multi-artifact-distributor",
  "generator_version": "2.0.0-universal",
  "learning_id": "LEARN-EVO-hf-ai-sage-gigachat4-37b-a4b-learnings",
  "canonical_classification": "candidate_directive"
}
PROVENANCE_END -->
> **Provenance**: Harvested from [hf-ai-sage-gigachat4-37b-a4b-learnings](unknown) (Revision: `HEAD`).  
> **License**: Open-Source | **Timestamp**: `2027-01-01T08:15:27.724Z`  
> **Learning ID**: `LEARN-EVO-hf-ai-sage-gigachat4-37b-a4b-learnings`


## Lifecycle Status
- **Current Status**: `QUARANTINED_REJECT`
- **Rejection / Holding Reason**: Rejected fail-closed: MISSING_SOURCE_URI: Knowledge has no source URL or locator; NO_EVIDENCE_RECORDS: Knowledge item has zero associated evidence records
- **Retry Eligibility**: `YES`
- **Candidate Domain**: Domain K

## Original Learning Payload (100% Preserved)
**RULE**:
In causal models operating with YaRN extrapolation beyond $100,000$ tokens, output logits MUST be bound using a hyperbolic tangent soft-capping envelope (`final_logit_softcapping: 30.0`), and attention scores prior to softmax MUST NOT omit the temperature scaling factor derived from the YaRN ramp function ($\beta_{\text{fast}}, \beta_{\text{slow}}$).

**WHY**:
As sequence lengths scale toward $1,048,576$, position interpolation artifacts from YaRN accumulate in the final transformer layers. High-norm embeddings generate logit dynamic ranges in excess of $[-120, +120]$. In FP8/BF16 cross-entropy operations, this causes standard softmax to zero out probabilities for all tokens except the maximum, inducing deterministic repetitive degeneration or gradient underflow during autoregressive generation.

**WHEN TO APPLY**:
All language models supporting maximum sequence lengths $\ge 131,072$ tokens utilizing RoPE scaling (`type: yarn`) and generating in BF16 or FP8.

**VERIFIED IMPLEMENTATION PATTERN**:
```python
import torch
import torch.nn as nn
import math

class SoftCappedLMHead(nn.Module):
    def __init__(
        self,
        hidden_size: int = 2560,
        vocab_size: int = 128256,
        softcapping_limit: float = 30.0
    ):
        super().__init__()
        self.hidden_size = hidden_size
        self.vocab_size = vocab_size
        self.softcapping_limit = softcapping_limit
        self.weight = nn.Parameter(torch.empty(vocab_size, hidden_size))
        nn.init.normal_(self.weight, std=0.006)

    def forward(self, hidden_states: torch.Tensor) -> torch.Tensor:
        # Linear projection
        logits = F.linear(hidden_states, self.weight) # [B, L, Vocab]
        
        # Soft-capping formula: cap * tanh(logits / cap)
        if self.softcapping_limit is not None and self.softcapping_limit > 0.0:
            logits = logits / self.softcapping_limit
            logits = torch.tanh(logits)
            logits = logits * self.softcapping_limit

        return logits
```

**NEGATIVE CONSTRAINT**:
```python
# ANTI-PATTERN: Direct linear projection without logit capping on 1M token contexts.
# Allows logits to reach extreme unbounded floats, blowing up softmax in fp8/bf16.
def bad_lm_head(hidden_states, weight):
    return torch.matmul(hidden_states, weight.t())
```

## Quality Gate Validation Dimensions
```json
{
  "validator_version": "0.1.0",
  "validated_at": "2027-01-01T08:15:27.939Z",
  "decision": "REJECT",
  "decision_reason": "Rejected fail-closed: MISSING_SOURCE_URI: Knowledge has no source URL or locator; NO_EVIDENCE_RECORDS: Knowledge item has zero associated evidence records",
  "recommended_action": "REJECT_FAIL_CLOSED",
  "confidence_score": 0,
  "confidence_justification": "Evaluated across 7 dimensions (Score: 0%). Source=FAIL (UNTRUSTED_EXTERNAL), Evidence=WARN (0 effective sources), Correctness=PASS, Reusability=PASS, Completeness=PASS, Freshness=WARN, Conflict=PASS.",
  "item": {
    "id": "cand-1798791327939",
    "title": "Logit Soft-Capping & RoPE YaRN Boundedness Invariant",
    "category": "ENGINEERING_PATTERN",
    "domain": "ARCHITECTURE",
    "source_id": "hf-ai-sage-gigachat4-37b-a4b-learnings",
    "source_uri": "",
    "source_version": "HEAD",
    "content_hash": "b93dd46c52a95a93a11e1dfaa0adc0776fc8409d03319c20a264740cae33b577"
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
        "Harvested/verified timestamp recorded: 2027-01-01T08:15:27.939Z"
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
  "auth_token": "298b16798e8a344affcd191a2608e4b0397e1c99b5642053a0c35b6e3c3ed81c"
}
```

## Remediation Checklist to Enable Promotion
- [ ] Verify empirical reproducibility on isolated sandbox fixture.
- [ ] Add missing implementation code block or negative constraint.
- [ ] Authorize human signature token if targeting Core laws or Domain M.
