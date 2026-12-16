# Candidate Directive: [CD-AXE9] Multi-Turn Scratchpad State Compaction Invariant

<!-- PROVENANCE_START
{
  "source_repository": "hf-fishaudio-realtime1-mini-thinker-learnings",
  "source_url": "unknown",
  "source_version": "HEAD",
  "license": "Open-Source",
  "timestamp": "2026-12-16T09:51:38.207Z",
  "ai_provider": "universal-multi-artifact-distributor",
  "generator_version": "2.0.0-universal",
  "learning_id": "LEARN-EVO-hf-fishaudio-realtime1-mini-thinker-learnings",
  "canonical_classification": "candidate_directive"
}
PROVENANCE_END -->
> **Provenance**: Harvested from [hf-fishaudio-realtime1-mini-thinker-learnings](unknown) (Revision: `HEAD`).  
> **License**: Open-Source | **Timestamp**: `2026-12-16T09:51:38.207Z`  
> **Learning ID**: `LEARN-EVO-hf-fishaudio-realtime1-mini-thinker-learnings`


## Lifecycle Status
- **Current Status**: `QUARANTINED_REJECT`
- **Rejection / Holding Reason**: Rejected fail-closed: MISSING_SOURCE_URI: Knowledge has no source URL or locator; NO_EVIDENCE_RECORDS: Knowledge item has zero associated evidence records
- **Retry Eligibility**: `YES`
- **Candidate Domain**: Domain G

## Original Learning Payload (100% Preserved)
**RULE**:
In conversational reasoning agents executing latent reasoning (`<think>...</think>`), the runtime context manager MUST dynamically purge past assistant `<think>` blocks from context memory upon turn completion, retaining ONLY the externalized response and structured tool interactions. 

**WHY**:
Accumulating raw cognitive traces over extended real-time voice sessions ($>10$ turns) monotonically exhausts LLM context buffers, drives quadratic KV cache memory degradation, slows down Prefill time ($O(N)$), and induces "reasoning drift," where the model patterns its new internal thoughts off stale, out-of-context prior thoughts instead of immediate user inputs.

**WHEN TO APPLY**:
State-management loops of multi-turn conversational agents deploying chain-of-thought, extended thinking, or voice duplex interactions.

**VERIFIED IMPLEMENTATION PATTERN**:
```python
import re
from typing import List, Dict

class ConversationContextManager:
    THINK_REGEX = re.compile(r"<think>.*?</think>\s*", flags=re.DOTALL)

    @classmethod
    def prune_assistant_turn(cls, turn_content: str) -> str:
        """Removes reasoning tokens prior to persisting into multi-turn history."""
        cleaned = cls.THINK_REGEX.sub("", turn_content).strip()
        return cleaned

    def compile_history_for_prefill(self, turns: List[Dict[str, str]]) -> List[Dict[str, str]]:
        compiled = []
        last_idx = len(turns) - 1
        
        for i, turn in enumerate(turns):
            if turn["role"] == "assistant" and i != last_idx:
                # Historical assistant turns must not retain think tokens
                clean_content = self.prune_assistant_turn(turn["content"])
                compiled.append({"role": "assistant", "content": clean_content})
            else:
                compiled.append(turn)
        return compiled
```

**NEGATIVE CONSTRAINT**:
```python
# ANTI-PATTERN: Persisting raw generation output directly into rolling context
history.append({"role": "assistant", "content": full_model_generation})
# Leaks thousands of intermediate think tokens into future turn evaluation!
```

**VERIFICATION METHOD**:
```python
def test_context_compaction():
    mgr = ConversationContextManager()
    raw_generation = "<think>Compute velocity. Caller seems angry.</think>Hello, how can I help?"

## Quality Gate Validation Dimensions
```json
{
  "validator_version": "0.1.0",
  "validated_at": "2026-12-16T09:51:38.385Z",
  "decision": "REJECT",
  "decision_reason": "Rejected fail-closed: MISSING_SOURCE_URI: Knowledge has no source URL or locator; NO_EVIDENCE_RECORDS: Knowledge item has zero associated evidence records",
  "recommended_action": "REJECT_FAIL_CLOSED",
  "confidence_score": 0,
  "confidence_justification": "Evaluated across 7 dimensions (Score: 0%). Source=FAIL (UNTRUSTED_EXTERNAL), Evidence=WARN (0 effective sources), Correctness=PASS, Reusability=PASS, Completeness=PASS, Freshness=WARN, Conflict=PASS.",
  "item": {
    "id": "cand-1797414698385",
    "title": "Multi-Turn Scratchpad State Compaction Invariant",
    "category": "ENGINEERING_PATTERN",
    "domain": "ARCHITECTURE",
    "source_id": "hf-fishaudio-realtime1-mini-thinker-learnings",
    "source_uri": "",
    "source_version": "HEAD",
    "content_hash": "11b6ed7f9bae942261cb35a73f2fa5524677152fbad7b1bc3a2d60dbba2ddb4f"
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
        "Harvested/verified timestamp recorded: 2026-12-16T09:51:38.385Z"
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
  "auth_token": "27cd87270c890f091ab7963e3131e816cc3be417cd6fee06b86d5327d499c35d"
}
```

## Remediation Checklist to Enable Promotion
- [ ] Verify empirical reproducibility on isolated sandbox fixture.
- [ ] Add missing implementation code block or negative constraint.
- [ ] Authorize human signature token if targeting Core laws or Domain M.
