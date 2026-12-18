# Candidate Directive: [CD-L1L2] Autoregressive Generation Loop Termination Invariant

<!-- PROVENANCE_START
{
  "source_repository": "hf-bilgem-ai-bilge-9b-base-learnings",
  "source_url": "unknown",
  "source_version": "HEAD",
  "license": "Open-Source",
  "timestamp": "2026-12-18T18:54:43.316Z",
  "ai_provider": "universal-multi-artifact-distributor",
  "generator_version": "2.0.0-universal",
  "learning_id": "LEARN-EVO-hf-bilgem-ai-bilge-9b-base-learnings",
  "canonical_classification": "candidate_directive"
}
PROVENANCE_END -->
> **Provenance**: Harvested from [hf-bilgem-ai-bilge-9b-base-learnings](unknown) (Revision: `HEAD`).  
> **License**: Open-Source | **Timestamp**: `2026-12-18T18:54:43.316Z`  
> **Learning ID**: `LEARN-EVO-hf-bilgem-ai-bilge-9b-base-learnings`


## Lifecycle Status
- **Current Status**: `QUARANTINED_REJECT`
- **Rejection / Holding Reason**: Rejected fail-closed: MISSING_SOURCE_URI: Knowledge has no source URL or locator; NO_EVIDENCE_RECORDS: Knowledge item has zero associated evidence records
- **Retry Eligibility**: `YES`
- **Candidate Domain**: Domain K

## Original Learning Payload (100% Preserved)
**RULE**:
Generation loops MUST enforce an explicit multi-token termination condition contract combining: (1) token-level EOS matching against a verified set of stop token IDs, (2) strict sequence-length bounding against remaining context-window budget, and (3) repetition penalty/repetition frequency caps. Autoregressive inference loops MUST NOT rely solely on model-emitted `<eos>` token prediction.

**WHY**:
Base foundation models (like `Bilge-9B-base`) that have not undergone supervised instruction fine-tuning (SFT) or RLHF lack systematic conversational stopping behaviors. When prompted without strict context caps or multi-token stop conditions, base models experience degenerative repetition loops, hallucination drift, and indefinite text output until hardware VRAM is exhausted or context-window boundaries overflow, producing token corruption or runtime memory fault exceptions.

**WHEN TO APPLY**:
All text generation pipelines, inference runners, evaluation benchmarks, and token streaming endpoints interfacing with base models.

**VERIFIED IMPLEMENTATION PATTERN**:
```python
from typing import List, Set, Optional
import torch

class SafeGenerationController:
    def __init__(
        self,
        eos_token_ids: Set[int],
        max_context_length: int,
        max_new_tokens: int,
        repetition_window: int = 64,
        max_repeated_ngram: int = 3
    ):
        self.eos_token_ids = set(eos_token_ids)
        self.max_context_length = max_context_length
        self.max_new_tokens = max_new_tokens
        self.repetition_window = repetition_window
        self.max_repeated_ngram = max_repeated_ngram

    def should_terminate(
        self,
        current_sequence: List[int],
        initial_prompt_length: int
    ) -> Tuple[bool, str]:
        total_len = len(current_sequence)
        generated_len = total_len - initial_prompt_length

        # Invariant 1: Generated token count cap
        if generated_len >= self.max_new_tokens:
            return True, "MAX_NEW_TOKENS_REACHED"

        # Invariant 2: Context window budget preservation
        if total_len >= self.max_context_length:
            return True, "CONTEXT_LIMIT_EXCEEDED"

        # Invariant 3: Explicit EOS token detection
        if current_sequence[-1] in self.eos_token_ids:
            return True, "EOS_DETECTED"

## Quality Gate Validation Dimensions
```json
{
  "validator_version": "0.1.0",
  "validated_at": "2026-12-18T18:54:43.525Z",
  "decision": "REJECT",
  "decision_reason": "Rejected fail-closed: MISSING_SOURCE_URI: Knowledge has no source URL or locator; NO_EVIDENCE_RECORDS: Knowledge item has zero associated evidence records",
  "recommended_action": "REJECT_FAIL_CLOSED",
  "confidence_score": 0,
  "confidence_justification": "Evaluated across 7 dimensions (Score: 0%). Source=FAIL (UNTRUSTED_EXTERNAL), Evidence=WARN (0 effective sources), Correctness=PASS, Reusability=PASS, Completeness=PASS, Freshness=WARN, Conflict=PASS.",
  "item": {
    "id": "cand-1797620083525",
    "title": "Autoregressive Generation Loop Termination Invariant",
    "category": "ENGINEERING_PATTERN",
    "domain": "ARCHITECTURE",
    "source_id": "hf-bilgem-ai-bilge-9b-base-learnings",
    "source_uri": "",
    "source_version": "HEAD",
    "content_hash": "f053d9ec1cf0cf1e7e061763a58d1d2c95b56397feb2e6521a5258cb49c26aaa"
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
        "Harvested/verified timestamp recorded: 2026-12-18T18:54:43.525Z"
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
  "auth_token": "cfb1f39c83ccde0e008324b67cc8a9fc039af55e698ae4231f18cb52d2fc6bbf"
}
```

## Remediation Checklist to Enable Promotion
- [ ] Verify empirical reproducibility on isolated sandbox fixture.
- [ ] Add missing implementation code block or negative constraint.
- [ ] Authorize human signature token if targeting Core laws or Domain M.
