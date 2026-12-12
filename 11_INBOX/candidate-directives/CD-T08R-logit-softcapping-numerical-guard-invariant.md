# Candidate Directive: [CD-T08R] Logit Softcapping Numerical Guard Invariant

<!-- PROVENANCE_START
{
  "source_repository": "hf-autotrust-gev-26b-decide-nvfp4-learnings",
  "source_url": "unknown",
  "source_version": "HEAD",
  "license": "Open-Source",
  "timestamp": "2026-12-12T12:18:58.891Z",
  "ai_provider": "universal-multi-artifact-distributor",
  "generator_version": "2.0.0-universal",
  "learning_id": "LEARN-EVO-hf-autotrust-gev-26b-decide-nvfp4-learnings",
  "canonical_classification": "candidate_directive"
}
PROVENANCE_END -->
> **Provenance**: Harvested from [hf-autotrust-gev-26b-decide-nvfp4-learnings](unknown) (Revision: `HEAD`).  
> **License**: Open-Source | **Timestamp**: `2026-12-12T12:18:58.891Z`  
> **Learning ID**: `LEARN-EVO-hf-autotrust-gev-26b-decide-nvfp4-learnings`


## Lifecycle Status
- **Current Status**: `QUARANTINED_REJECT`
- **Rejection / Holding Reason**: Rejected fail-closed: MISSING_SOURCE_URI: Knowledge has no source URL or locator; NO_EVIDENCE_RECORDS: Knowledge item has zero associated evidence records
- **Retry Eligibility**: `YES`
- **Candidate Domain**: Domain K

## Original Learning Payload (100% Preserved)
**RULE**:
When an architecture defines `final_logit_softcapping` (or attention logit softcapping), the classification and generation runtime MUST apply the bounded hyperbolic tangent scaling:
$$\text{Logits}_{\text{capped}} = C \cdot \tanh\left(\frac{\text{Logits}}{C}\right)$$
prior to the evaluation of softmax, temperature scaling, top-k/top-p filtering, or cross-entropy loss computation. Softcapping MUST NOT be omitted or applied after temperature normalization.

**WHY**:
Uncapped logits in architectures pre-trained with softcapping (such as Gemma-2 and Gemma-4) will experience severe dynamic range mismatch. Softcapping keeps unnormalized logits strictly bounded within $(-C, +C)$ (here, $C = 30.0$). If omitted, logit magnitudes can reach $|x| > 80.0$, causing extreme probability sharpening ($P(y) \approx 1.0$), numerical overflow in half-precision softmax, and loss of calibrated System 1 decision scoring. Applying softcapping after temperature scales alters the effective asymptote, destroying the calibrated probability distribution.

**WHEN TO APPLY**:
Any forward pass, logit extraction, decision index calculation, or token generation pipeline implementing Gemma-family models with non-null `final_logit_softcapping`.

**VERIFIED IMPLEMENTATION PATTERN**:
```python
import torch
import torch.nn as nn
import torch.nn.functional as F

class SoftcappedLogitsHead(nn.Module):
    """
    Guarantees strict compliance with final_logit_softcapping invariants.
    """
    def __init__(self, hidden_size: int, vocab_size: int, softcapping_cap: float = 30.0):
        super().__init__()
        self.softcapping_cap = float(softcapping_cap)
        assert self.softcapping_cap > 0.0, "Logit softcapping threshold must be strictly positive."
        self.weight = nn.Parameter(torch.empty(vocab_size, hidden_size))

    def forward(self, hidden_states: torch.Tensor) -> torch.Tensor:
        # 1. Project to raw logits
        raw_logits = F.linear(hidden_states, self.weight)
        
        # 2. Enforce invariant: Logits = C * tanh(Logits / C)
        # Numerical guard: Compute in float32 if precision loss is detected
        orig_dtype = raw_logits.dtype
        if orig_dtype == torch.float16 or orig_dtype == torch.bfloat16:
            logits_fp32 = raw_logits.to(torch.float32)
            scaled = logits_fp32 / self.softcapping_cap
            capped_logits = torch.tanh(scaled) * self.softcapping_cap
            return capped_logits.to(orig_dtype)
        else:
            scaled = raw_logits / self.softcapping_cap
            return torch.tanh(scaled) * self.softcapping_cap
```

**NEGATIVE CONSTRAINT**:
```python
# ANTI-PATTERN: Temperature division before softcapping or omitting softcapping
def compute_probabilities_broken(raw_logits: torch.Tensor, temperature: float, cap: float = 30.0):
    # FATAL FLAW 1: Temperature applied inside tanh scaling destroys the mathematical bounding contract

## Quality Gate Validation Dimensions
```json
{
  "validator_version": "0.1.0",
  "validated_at": "2026-12-12T12:18:59.066Z",
  "decision": "REJECT",
  "decision_reason": "Rejected fail-closed: MISSING_SOURCE_URI: Knowledge has no source URL or locator; NO_EVIDENCE_RECORDS: Knowledge item has zero associated evidence records",
  "recommended_action": "REJECT_FAIL_CLOSED",
  "confidence_score": 0,
  "confidence_justification": "Evaluated across 7 dimensions (Score: 0%). Source=FAIL (UNTRUSTED_EXTERNAL), Evidence=WARN (0 effective sources), Correctness=PASS, Reusability=PASS, Completeness=PASS, Freshness=WARN, Conflict=PASS.",
  "item": {
    "id": "cand-1797077939066",
    "title": "Logit Softcapping Numerical Guard Invariant",
    "category": "ENGINEERING_PATTERN",
    "domain": "ARCHITECTURE",
    "source_id": "hf-autotrust-gev-26b-decide-nvfp4-learnings",
    "source_uri": "",
    "source_version": "HEAD",
    "content_hash": "a96453eba00c901d33ce917adf6a371b32acc4bcc28a721c1610269e1cea6613"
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
        "Harvested/verified timestamp recorded: 2026-12-12T12:18:59.066Z"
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
  "auth_token": "a9690a6ba009bed8ff20ac681e4fbabeaa6d996a2866cbb09d7f26557dea1390"
}
```

## Remediation Checklist to Enable Promotion
- [ ] Verify empirical reproducibility on isolated sandbox fixture.
- [ ] Add missing implementation code block or negative constraint.
- [ ] Authorize human signature token if targeting Core laws or Domain M.
