# Candidate Directive: [CD-VOSH] Double-Ended Logit Softcapping Calibration Guard

<!-- PROVENANCE_START
{
  "source_repository": "hf-autotrust-gev-26b-decide-learnings",
  "source_url": "unknown",
  "source_version": "HEAD",
  "license": "Open-Source",
  "timestamp": "2026-12-11T08:21:27.074Z",
  "ai_provider": "universal-multi-artifact-distributor",
  "generator_version": "2.0.0-universal",
  "learning_id": "LEARN-EVO-hf-autotrust-gev-26b-decide-learnings",
  "canonical_classification": "candidate_directive"
}
PROVENANCE_END -->
> **Provenance**: Harvested from [hf-autotrust-gev-26b-decide-learnings](unknown) (Revision: `HEAD`).  
> **License**: Open-Source | **Timestamp**: `2026-12-11T08:21:27.074Z`  
> **Learning ID**: `LEARN-EVO-hf-autotrust-gev-26b-decide-learnings`


## Lifecycle Status
- **Current Status**: `QUARANTINED_REJECT`
- **Rejection / Holding Reason**: Rejected fail-closed: MISSING_SOURCE_URI: Knowledge has no source URL or locator; NO_EVIDENCE_RECORDS: Knowledge item has zero associated evidence records
- **Retry Eligibility**: `YES`
- **Candidate Domain**: Domain H

## Original Learning Payload (100% Preserved)
**RULE**:
In models configured with logit softcapping ($C > 0$), any downstream scoring, system-one choice ranking, or sampling pipeline MUST NOT apply temperature scaling or top-k filtering directly to raw un-softcapped pre-logits. Softcapping MUST be applied prior to softmax normalization:
$$\text{logits}_{\text{capped}} = C \cdot \tanh\left(\frac{z}{C}\right)$$
Furthermore, log-likelihood evaluation over token choices MUST evaluate loss and probabilities using the softcapped distribution.

**WHY**:
If raw unbounded logits $z$ bypass softcapping during System 1 scoring, single outlier tokens produced by sparse MoE activation spikes dominate decision distribution calculations ($e^{z_i} \to \infty$). Conversely, applying softcapping twice (e.g. inside model forward and again in the generation sampler) compresses probability spreads towards uniform distribution, wiping out calibrated decision margins.

**WHEN TO APPLY**:
All decision-making, choice ranking, recommendation serving, and token likelihood scoring systems using architectures with explicit `final_logit_softcapping` (Gemma-4, Grok, etc.).

**VERIFIED IMPLEMENTATION PATTERN**:
```python
import torch
import torch.nn.functional as F

def compute_calibrated_decision_probabilities(
    raw_logits: torch.Tensor,
    choice_token_ids: list[int],
    softcap_value: float = 30.0,
    already_softcapped: bool = False
) -> torch.Tensor:
    """
    Safely computes normalized choice probabilities adhering to logit softcapping invariants.
    """
    if not already_softcapped and softcap_value > 0.0:
        # Strict softcapping invariant: C * tanh(z / C)
        capped_logits = softcap_value * torch.tanh(raw_logits / softcap_value)
    else:
        capped_logits = raw_logits

    # Isolate choice candidate logits
    choice_tensor = torch.tensor(choice_token_ids, device=raw_logits.device, dtype=torch.long)
    selected_logits = torch.index_select(capped_logits, dim=-1, index=choice_tensor)
    
    # Numerically stable calibrated categorical distribution
    probs = F.softmax(selected_logits, dim=-1)
    return probs
```

**NEGATIVE CONSTRAINT**:
```python
# ANTI-PATTERN: Stripping or bypassing softcapping prior to probability calculation,
# or computing standard CrossEntropyLoss directly on unscaled pre-logits.
def faulty_score_choices(pre_logits, choice_indices, softcap=30.0):
    # DEFECT: Ignores config.final_logit_softcapping = 30.0
    # Overflows float16 and corrupts decision calibration
    probs = torch.softmax(pre_logits[choice_indices], dim=-1)
    return probs

## Quality Gate Validation Dimensions
```json
{
  "validator_version": "0.1.0",
  "validated_at": "2026-12-11T08:21:27.233Z",
  "decision": "REJECT",
  "decision_reason": "Rejected fail-closed: MISSING_SOURCE_URI: Knowledge has no source URL or locator; NO_EVIDENCE_RECORDS: Knowledge item has zero associated evidence records",
  "recommended_action": "REJECT_FAIL_CLOSED",
  "confidence_score": 0,
  "confidence_justification": "Evaluated across 7 dimensions (Score: 0%). Source=FAIL (UNTRUSTED_EXTERNAL), Evidence=WARN (0 effective sources), Correctness=PASS, Reusability=PASS, Completeness=PASS, Freshness=WARN, Conflict=PASS.",
  "item": {
    "id": "cand-1796977287233",
    "title": "Double-Ended Logit Softcapping Calibration Guard",
    "category": "ENGINEERING_PATTERN",
    "domain": "ARCHITECTURE",
    "source_id": "hf-autotrust-gev-26b-decide-learnings",
    "source_uri": "",
    "source_version": "HEAD",
    "content_hash": "f404815108c379c498b0daa20fb3b9bb2fba2e8e817063ea7a76d8885a3f5bfe"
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
        "Harvested/verified timestamp recorded: 2026-12-11T08:21:27.233Z"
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
  "auth_token": "395fd1391e7e6b4ae4711aa630626c1bebdd589f89132a5bc4776e076aab2b38"
}
```

## Remediation Checklist to Enable Promotion
- [ ] Verify empirical reproducibility on isolated sandbox fixture.
- [ ] Add missing implementation code block or negative constraint.
- [ ] Authorize human signature token if targeting Core laws or Domain M.
