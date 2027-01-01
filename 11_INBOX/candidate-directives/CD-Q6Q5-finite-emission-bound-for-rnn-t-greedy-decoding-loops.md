# Candidate Directive: [CD-Q6Q5] Finite Emission Bound for RNN-T Greedy Decoding Loops

<!-- PROVENANCE_START
{
  "source_repository": "hf-ai-sage-gigaam-v4-learnings",
  "source_url": "unknown",
  "source_version": "HEAD",
  "license": "Open-Source",
  "timestamp": "2027-01-01T09:06:14.814Z",
  "ai_provider": "universal-multi-artifact-distributor",
  "generator_version": "2.0.0-universal",
  "learning_id": "LEARN-EVO-hf-ai-sage-gigaam-v4-learnings",
  "canonical_classification": "candidate_directive"
}
PROVENANCE_END -->
> **Provenance**: Harvested from [hf-ai-sage-gigaam-v4-learnings](unknown) (Revision: `HEAD`).  
> **License**: Open-Source | **Timestamp**: `2027-01-01T09:06:14.814Z`  
> **Learning ID**: `LEARN-EVO-hf-ai-sage-gigaam-v4-learnings`


## Lifecycle Status
- **Current Status**: `QUARANTINED_REJECT`
- **Rejection / Holding Reason**: Rejected fail-closed: MISSING_SOURCE_URI: Knowledge has no source URL or locator; NO_EVIDENCE_RECORDS: Knowledge item has zero associated evidence records
- **Retry Eligibility**: `YES`
- **Candidate Domain**: Domain H

## Original Learning Payload (100% Preserved)
**RULE**:
Every streaming or offline RNN-Transducer (RNN-T) greedy or beam search decoding implementation **MUST** enforce a strict, hard upper limit on the maximum emission iterations allowed per acoustic time frame (`max_symbols_per_step`). Under no circumstances may an RNN-T inference loop iterate conditionally on `symbol != blank` without a deterministic frame-bound counter.

**WHY**:
In RNN-T decoding, emitting a non-blank token advances the label index $u \leftarrow u + 1$ without advancing the acoustic frame index $t$. If an acoustic frame aligns with an ambiguous, noisy, or anomalous embedding, the Joint network can enter a degenerate state where $P(\text{blank} \mid h_t, y_u) < P(y \mid h_t, y_u)$ for any valid token $y$. Without a hard cap, the predictor state loop triggers an infinite loop or thread exhaustion, causing worker timeouts and memory allocation runaway (`OOM`).

**WHEN TO APPLY**:
Apply in all ASR, speech-to-text, and alignment engines implementing Transducer-style decoding (RNN-T, Conformer-RNNT, Zipformer/Zapformer RNNT, TDT) in Python, C++, CUDA, or Rust.

**VERIFIED IMPLEMENTATION PATTERN**:
```python
import torch

def rnnt_greedy_decode_frame(
    joint_network: torch.nn.Module,
    encoder_frame: torch.Tensor,       # Shape: [1, 1, D_enc]
    predictor_state: torch.Tensor,      # Shape: [L, 1, D_pred]
    last_token: torch.Tensor,           # Shape: [1, 1]
    blank_idx: int,
    max_symbols_per_step: int = 10
) -> tuple[list[int], torch.Tensor, torch.Tensor]:
    """
    Decodes a single acoustic frame enforcing finite symbol emission bounds.
    """
    emitted_tokens: list[int] = []
    symbols_emitted = 0

    # Invariant: Loop MUST terminate when blank is predicted OR limit is reached
    while symbols_emitted < max_symbols_per_step:
        # joint_network projects (h_t, y_u) -> (1, 1, 1, num_classes)
        logits = joint_network(encoder_frame, predictor_state, last_token)
        predicted_token = int(torch.argmax(logits.squeeze(), dim=-1).item())

        if predicted_token == blank_idx:
            # Acoustic frame consumed; proceed to t + 1
            break

        # Non-blank token emitted; append and advance predictor state
        emitted_tokens.append(predicted_token)
        last_token = torch.tensor([[predicted_token]], device=encoder_frame.device, dtype=torch.long)
        predictor_state = joint_network.forward_predictor(last_token, predictor_state)
        symbols_emitted += 1

    # Invariant guaranteed: Loop never exceeds max_symbols_per_step
    return emitted_tokens, predictor_state, last_token
```

**NEGATIVE CONSTRAINT**:
```python

## Quality Gate Validation Dimensions
```json
{
  "validator_version": "0.1.0",
  "validated_at": "2027-01-01T09:06:15.050Z",
  "decision": "REJECT",
  "decision_reason": "Rejected fail-closed: MISSING_SOURCE_URI: Knowledge has no source URL or locator; NO_EVIDENCE_RECORDS: Knowledge item has zero associated evidence records",
  "recommended_action": "REJECT_FAIL_CLOSED",
  "confidence_score": 0,
  "confidence_justification": "Evaluated across 7 dimensions (Score: 0%). Source=FAIL (UNTRUSTED_EXTERNAL), Evidence=WARN (0 effective sources), Correctness=PASS, Reusability=PASS, Completeness=PASS, Freshness=WARN, Conflict=PASS.",
  "item": {
    "id": "cand-1798794375050",
    "title": "Finite Emission Bound for RNN-T Greedy Decoding Loops",
    "category": "ENGINEERING_PATTERN",
    "domain": "ARCHITECTURE",
    "source_id": "hf-ai-sage-gigaam-v4-learnings",
    "source_uri": "",
    "source_version": "HEAD",
    "content_hash": "ed212456598a4322118ae02b767380fe52938daf5d8e950e0bfd2d68f1220d38"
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
        "Harvested/verified timestamp recorded: 2027-01-01T09:06:15.051Z"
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
  "auth_token": "69f401b0e20502335b064045c26db6f0af6edf5141247985d64a5ccd77118ad8"
}
```

## Remediation Checklist to Enable Promotion
- [ ] Verify empirical reproducibility on isolated sandbox fixture.
- [ ] Add missing implementation code block or negative constraint.
- [ ] Authorize human signature token if targeting Core laws or Domain M.
