# Candidate Directive: [CD-0IEQ] Invariant Forward-Pass Schema Logit Masking

<!-- PROVENANCE_START
{
  "source_repository": "hf-cloudflare-clef-2-learnings",
  "source_url": "unknown",
  "source_version": "HEAD",
  "license": "Open-Source",
  "timestamp": "2026-12-19T10:02:32.654Z",
  "ai_provider": "universal-multi-artifact-distributor",
  "generator_version": "2.0.0-universal",
  "learning_id": "LEARN-EVO-hf-cloudflare-clef-2-learnings",
  "canonical_classification": "candidate_directive"
}
PROVENANCE_END -->
> **Provenance**: Harvested from [hf-cloudflare-clef-2-learnings](unknown) (Revision: `HEAD`).  
> **License**: Open-Source | **Timestamp**: `2026-12-19T10:02:32.654Z`  
> **Learning ID**: `LEARN-EVO-hf-cloudflare-clef-2-learnings`


## Lifecycle Status
- **Current Status**: `QUARANTINED_REJECT`
- **Rejection / Holding Reason**: Rejected fail-closed: MISSING_SOURCE_URI: Knowledge has no source URL or locator; NO_EVIDENCE_RECORDS: Knowledge item has zero associated evidence records
- **Retry Eligibility**: `YES`
- **Candidate Domain**: Domain I

## Original Learning Payload (100% Preserved)
**RULE**:
When serving structured decision schemas through a joint transformer head, all softmax and probability reduction operations MUST be computed exclusively over the active, valid option indices for each specific question, using strict `-inf` masking before softmax. Models MUST NOT perform softmax over a pre-allocated fixed-width head buffer containing padded or inactive option slots.

**WHY**:
Joint prediction heads allocate a static tensor dimension for the maximum allowable options per question (e.g., $K=64$). If softmax is executed across the entire tensor slice without strict masking of unused option positions, probability mass bleeds into ghost labels. Even an unmasked slot with a low logit (e.g., $-15.0$) steals finite probability mass from real options, corrupting confidence metrics, biasing expected value calculations in ordinal scoring, and breaking downstream validation assertions that enforce $\sum P_i = 1.0$ across defined schema options.

**WHEN TO APPLY**:
Apply in any machine learning serving layer, custom PyTorch classification head, or agent decision engine where dynamic schemas (varying numbers of allowed categories per question) are evaluated against fixed-width GPU tensor outputs.

**VERIFIED IMPLEMENTATION PATTERN**:
```python
import torch
import torch.nn.functional as F
from typing import List, Dict, Any

def compute_masked_option_probabilities(
    raw_logits: torch.Tensor,
    question_option_counts: List[int],
    max_options: int
) -> List[torch.Tensor]:
    """
    Computes valid probability distributions per question across a variable schema.
    
    Args:
        raw_logits: Tensor of shape [batch_size, num_questions, max_options] in float32.
        question_option_counts: List of valid options count for each question.
        max_options: Static dimension of the model head output.
        
    Returns:
        List of 1D Tensors containing exact probability distributions summing to 1.0.
    """
    assert raw_logits.dtype == torch.float32, "Logits must be upcast to float32 before softmax"
    assert raw_logits.shape[-1] == max_options, f"Dimension mismatch: expected {max_options}, got {raw_logits.shape[-1]}"
    
    normalized_distributions = []
    
    # Process batch index 0 (or iterate over batch dimension)
    batch_logits = raw_logits[0]  # Shape: [num_questions, max_options]
    
    for q_idx, valid_count in enumerate(question_option_counts):
        if valid_count <= 0:
            raise ValueError(f"Question at index {q_idx} specifies invalid option count: {valid_count}")
        if valid_count > max_options:
            raise ValueError(f"Question at index {q_idx} exceeds maximum head capacity: {valid_count} > {max_options}")
        
        # Slice only the logits allocated to valid schema options
        valid_logits = batch_logits[q_idx, :valid_count]
        
        # Numerically stable softmax isolated strictly to the valid subset

## Quality Gate Validation Dimensions
```json
{
  "validator_version": "0.1.0",
  "validated_at": "2026-12-19T10:02:32.880Z",
  "decision": "REJECT",
  "decision_reason": "Rejected fail-closed: MISSING_SOURCE_URI: Knowledge has no source URL or locator; NO_EVIDENCE_RECORDS: Knowledge item has zero associated evidence records",
  "recommended_action": "REJECT_FAIL_CLOSED",
  "confidence_score": 0,
  "confidence_justification": "Evaluated across 7 dimensions (Score: 0%). Source=FAIL (UNTRUSTED_EXTERNAL), Evidence=WARN (0 effective sources), Correctness=PASS, Reusability=PASS, Completeness=PASS, Freshness=WARN, Conflict=PASS.",
  "item": {
    "id": "cand-1797674552880",
    "title": "Invariant Forward-Pass Schema Logit Masking",
    "category": "ENGINEERING_PATTERN",
    "domain": "ARCHITECTURE",
    "source_id": "hf-cloudflare-clef-2-learnings",
    "source_uri": "",
    "source_version": "HEAD",
    "content_hash": "add205ad9b91c4a64575a44766072099ae053b7336154a4278e4be4fc7faabb3"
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
        "Harvested/verified timestamp recorded: 2026-12-19T10:02:32.880Z"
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
  "auth_token": "7cacb98dc235a2564d3e505555850b14f75de6e3857befa2185a467964eccd13"
}
```

## Remediation Checklist to Enable Promotion
- [ ] Verify empirical reproducibility on isolated sandbox fixture.
- [ ] Add missing implementation code block or negative constraint.
- [ ] Authorize human signature token if targeting Core laws or Domain M.
