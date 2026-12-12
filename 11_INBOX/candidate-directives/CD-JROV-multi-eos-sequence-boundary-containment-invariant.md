# Candidate Directive: [CD-JROV] Multi-EOS Sequence Boundary Containment Invariant

<!-- PROVENANCE_START
{
  "source_repository": "hf-autotrust-glm5.3-flash-e224-dgx-spark-learnings",
  "source_url": "unknown",
  "source_version": "HEAD",
  "license": "Open-Source",
  "timestamp": "2026-12-12T11:15:48.667Z",
  "ai_provider": "universal-multi-artifact-distributor",
  "generator_version": "2.0.0-universal",
  "learning_id": "LEARN-EVO-hf-autotrust-glm5.3-flash-e224-dgx-spark-learnings",
  "canonical_classification": "candidate_directive"
}
PROVENANCE_END -->
> **Provenance**: Harvested from [hf-autotrust-glm5.3-flash-e224-dgx-spark-learnings](unknown) (Revision: `HEAD`).  
> **License**: Open-Source | **Timestamp**: `2026-12-12T11:15:48.667Z`  
> **Learning ID**: `LEARN-EVO-hf-autotrust-glm5.3-flash-e224-dgx-spark-learnings`


## Lifecycle Status
- **Current Status**: `QUARANTINED_REJECT`
- **Rejection / Holding Reason**: Rejected fail-closed: MISSING_SOURCE_URI: Knowledge has no source URL or locator; NO_EVIDENCE_RECORDS: Knowledge item has zero associated evidence records
- **Retry Eligibility**: `YES`
- **Candidate Domain**: Domain G

## Original Learning Payload (100% Preserved)
**RULE**:
When configuring generation runtimes for models with multi-token EOS termination policies (such as `eos_token_id: [154820, 154827, 154829]`), the inference engine tokenizer AND sampling scheduler MUST implement explicit termination checks against the full token ID set using an $O(1)$ hash set or bitmask. Runtimes MUST NOT cast `eos_token_id` to a single scalar or evaluate termination solely by string deserialization of `<|endoftext|>`.

**WHY**:
Modern multi-modal conversational formats separate turn endings (`<|observation|>`, `<|user|>`, `<|assistant|>`) via distinct structural tokens. Treating `eos_token_id` as a single integer (e.g., standard Hugging Face behavior taking `eos_token_id[0]`) causes the engine to skip intermediate stop tokens (`154827`, `154829`), allowing the generation loop to run until reaching `max_model_len` (1,048,576 tokens). This leads to KV cache exhaustion and OOM crashes across the distributed memory fabric.

**WHEN TO APPLY**:
Universal invariant for all inference engines (vLLM, SGLang, TensorRT-LLM) when hosting models that declare a list or array of EOS tokens in `config.json` or `generation_config.json`.

**VERIFIED IMPLEMENTATION PATTERN**:
```python
from typing import Sequence, Union

class SequenceTerminationChecker:
    __slots__ = ("_eos_token_ids", "_pad_token_id")

    def __init__(self, eos_token_id: Union[int, Sequence[int]], pad_token_id: int):
        if isinstance(eos_token_id, int):
            self._eos_token_ids = frozenset([eos_token_id])
        elif isinstance(eos_token_id, (list, tuple, set)):
            self._eos_token_ids = frozenset(int(tok) for tok in eos_token_id)
        else:
            raise TypeError(f"Invalid eos_token_id type: {type(eos_token_id)}")
        
        self._pad_token_id = int(pad_token_id)

    @property
    def eos_token_ids(self) -> frozenset[int]:
        return self._eos_token_ids

    def is_terminated(self, token_id: int) -> bool:
        """O(1) branch-free sequence boundary verification."""
        return token_id in self._eos_token_ids

    def mask_completed_sequences(
        self, 
        last_tokens: torch.Tensor, 
        active_mask: torch.Tensor
    ) -> torch.Tensor:
        """
        In-place batch update of active sequence masks.
        last_tokens: [batch_size] (int64)
        active_mask: [batch_size] (bool)
        """
        # Build tensor mask matching any EOS id
        is_eos = torch.zeros_like(active_mask, dtype=torch.bool)
        for eos_id in self._eos_token_ids:
            is_eos |= (last_tokens == eos_id)

## Quality Gate Validation Dimensions
```json
{
  "validator_version": "0.1.0",
  "validated_at": "2026-12-12T11:15:48.846Z",
  "decision": "REJECT",
  "decision_reason": "Rejected fail-closed: MISSING_SOURCE_URI: Knowledge has no source URL or locator; NO_EVIDENCE_RECORDS: Knowledge item has zero associated evidence records",
  "recommended_action": "REJECT_FAIL_CLOSED",
  "confidence_score": 0,
  "confidence_justification": "Evaluated across 7 dimensions (Score: 0%). Source=FAIL (UNTRUSTED_EXTERNAL), Evidence=WARN (0 effective sources), Correctness=PASS, Reusability=PASS, Completeness=PASS, Freshness=WARN, Conflict=PASS.",
  "item": {
    "id": "cand-1797074148846",
    "title": "Multi-EOS Sequence Boundary Containment Invariant",
    "category": "ENGINEERING_PATTERN",
    "domain": "ARCHITECTURE",
    "source_id": "hf-autotrust-glm5.3-flash-e224-dgx-spark-learnings",
    "source_uri": "",
    "source_version": "HEAD",
    "content_hash": "9780e52feb5d836a22f1d8f9a748beefac34d7fc6dde0982b02ce087d3fb38c5"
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
        "Harvested/verified timestamp recorded: 2026-12-12T11:15:48.846Z"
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
  "auth_token": "6ccdc5b035a06baab694a764a191369fdca8ad517b20a4ff2b0f164b84aa22e7"
}
```

## Remediation Checklist to Enable Promotion
- [ ] Verify empirical reproducibility on isolated sandbox fixture.
- [ ] Add missing implementation code block or negative constraint.
- [ ] Authorize human signature token if targeting Core laws or Domain M.
