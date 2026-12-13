# Candidate Directive: [CD-IF17] Dual-EOS Ingestion and Streaming Tokenizer Termination Invariant

<!-- PROVENANCE_START
{
  "source_repository": "hf-xiaomimimo-mimo-v2.6-distill-qwen-9b-learnings",
  "source_url": "unknown",
  "source_version": "HEAD",
  "license": "Open-Source",
  "timestamp": "2026-12-13T13:50:23.709Z",
  "ai_provider": "universal-multi-artifact-distributor",
  "generator_version": "2.0.0-universal",
  "learning_id": "LEARN-EVO-hf-xiaomimimo-mimo-v2.6-distill-qwen-9b-learnings",
  "canonical_classification": "candidate_directive"
}
PROVENANCE_END -->
> **Provenance**: Harvested from [hf-xiaomimimo-mimo-v2.6-distill-qwen-9b-learnings](unknown) (Revision: `HEAD`).  
> **License**: Open-Source | **Timestamp**: `2026-12-13T13:50:23.709Z`  
> **Learning ID**: `LEARN-EVO-hf-xiaomimimo-mimo-v2.6-distill-qwen-9b-learnings`


## Lifecycle Status
- **Current Status**: `QUARANTINED_REJECT`
- **Rejection / Holding Reason**: Rejected fail-closed: MISSING_SOURCE_URI: Knowledge has no source URL or locator; NO_EVIDENCE_RECORDS: Knowledge item has zero associated evidence records
- **Retry Eligibility**: `YES`
- **Candidate Domain**: Domain K

## Original Learning Payload (100% Preserved)
**RULE**:
Autonomous agent runtimes interfacing with models specifying multi-token EOS arrays (`generation_config.json: "eos_token_id": [248046, 248044]`) MUST terminate generation if *any* token within the EOS set is encountered. Decoders and streaming proxies MUST NOT wait for an `exclusive-AND` condition or hardcode the single `eos_token` listed in `tokenizer_config.json`.

**WHY**:
In `MiMo-V2.6`, `248044` corresponds to `<|im_end|>` (turn completion) while `248046` corresponds to an explicit thinking block conclusion token. If an agent harness validates only against `tokenizer_config.json["eos_token"]` (`<|im_end|>`), the engine will continue generating unprompted garbage tokens or hallucinated user turns when `248046` is emitted as an architectural boundary, breaking tool execution payloads and draining context budgets.

**WHEN TO APPLY**:
Every client parsing generation streams from `MiMo-V2.6-Distill-Qwen-9B` or any dual-thought/chat distillation checkpoint.

**VERIFIED IMPLEMENTATION PATTERN**:
```python
from typing import Set, Iterable, Union

class MultimodalTokenTerminationGuard:
    def __init__(self, eos_token_ids: Union[int, Iterable[int]]):
        if isinstance(eos_token_ids, int):
            self.eos_token_ids: Set[int] = {eos_token_ids}
        else:
            self.eos_token_ids: Set[int] = set(eos_token_ids)

    def is_terminated(self, token_id: int) -> bool:
        """
        O(1) membership check prevents out-of-order execution leakage.
        """
        return token_id in self.eos_token_ids

    def filter_stream(self, token_stream: Iterable[int]) -> Iterable[int]:
        for token in token_stream:
            if self.is_terminated(token):
                break
            yield token
```

**NEGATIVE CONSTRAINT**:
```python
# ANTI-PATTERN: Hardcoding single token match against tokenizer.eos_token_id
def check_eos(token_id: int, tokenizer):
    # BUG: If tokenizer.eos_token_id is 248044, token 248046 slips through
    # and results in infinite generation loops during tool calls.
    return token_id == tokenizer.eos_token_id
```

**VERIFICATION METHOD**:
Execute parameterized unit tests validating all configured EOS ids:
```python
def test_dual_eos_termination():
    eos_set = {248046, 248044}
    guard = MultimodalTokenTerminationGuard(eos_set)
    assert guard.is_terminated(248046) is True

## Quality Gate Validation Dimensions
```json
{
  "validator_version": "0.1.0",
  "validated_at": "2026-12-13T13:50:23.899Z",
  "decision": "REJECT",
  "decision_reason": "Rejected fail-closed: MISSING_SOURCE_URI: Knowledge has no source URL or locator; NO_EVIDENCE_RECORDS: Knowledge item has zero associated evidence records",
  "recommended_action": "REJECT_FAIL_CLOSED",
  "confidence_score": 0,
  "confidence_justification": "Evaluated across 7 dimensions (Score: 0%). Source=FAIL (UNTRUSTED_EXTERNAL), Evidence=WARN (0 effective sources), Correctness=PASS, Reusability=PASS, Completeness=PASS, Freshness=WARN, Conflict=PASS.",
  "item": {
    "id": "cand-1797169823899",
    "title": "Dual-EOS Ingestion and Streaming Tokenizer Termination Invariant",
    "category": "ENGINEERING_PATTERN",
    "domain": "ARCHITECTURE",
    "source_id": "hf-xiaomimimo-mimo-v2.6-distill-qwen-9b-learnings",
    "source_uri": "",
    "source_version": "HEAD",
    "content_hash": "a7862b5d20b44e3abf242251ff2bfc4bfbf47a9b23bc4eb862bf6d9157d67702"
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
        "Harvested/verified timestamp recorded: 2026-12-13T13:50:23.899Z"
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
  "auth_token": "e28920a6c79c80dfcb4aa88973ecc631326fe3a3deae5defae57e11dba7c2e4c"
}
```

## Remediation Checklist to Enable Promotion
- [ ] Verify empirical reproducibility on isolated sandbox fixture.
- [ ] Add missing implementation code block or negative constraint.
- [ ] Authorize human signature token if targeting Core laws or Domain M.
