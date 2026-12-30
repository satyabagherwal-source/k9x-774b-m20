# Candidate Directive: [CD-0TIC] Thinking Tag Boundary & Tokenizer Streaming Guard

<!-- PROVENANCE_START
{
  "source_repository": "hf-unsloth-flint-gguf-learnings",
  "source_url": "unknown",
  "source_version": "HEAD",
  "license": "Open-Source",
  "timestamp": "2026-12-30T09:11:10.497Z",
  "ai_provider": "universal-multi-artifact-distributor",
  "generator_version": "2.0.0-universal",
  "learning_id": "LEARN-EVO-hf-unsloth-flint-gguf-learnings",
  "canonical_classification": "candidate_directive"
}
PROVENANCE_END -->
> **Provenance**: Harvested from [hf-unsloth-flint-gguf-learnings](unknown) (Revision: `HEAD`).  
> **License**: Open-Source | **Timestamp**: `2026-12-30T09:11:10.497Z`  
> **Learning ID**: `LEARN-EVO-hf-unsloth-flint-gguf-learnings`


## Lifecycle Status
- **Current Status**: `QUARANTINED_REJECT`
- **Rejection / Holding Reason**: Rejected fail-closed: MISSING_SOURCE_URI: Knowledge has no source URL or locator; NO_EVIDENCE_RECORDS: Knowledge item has zero associated evidence records
- **Retry Eligibility**: `YES`
- **Candidate Domain**: Domain G

## Original Learning Payload (100% Preserved)
**RULE**:
Agentic chat templates exposing reasoning tokens (e.g., `<thought>...</thought>`) MUST register opening and closing tags as atomic, non-splittable special tokens in the tokenizer vocabulary AND implement non-greedy, state-driven streaming chunk parsers that prevent partial tag leaks to downstream tool-call interpreters.

**WHY**:
If `<thought>` is tokenized as separate characters (`<`, `thought`, `>`), temperature fluctuations and top-$p$ sampling can split the tag or produce partial matches (e.g., `<thought \n>`). Furthermore, if the streaming client emits raw chunks before confirming whether a tag boundary has completed, agentic harnesses (like SWE-bench or Terminal-Bench executors) will capture raw reasoning as bash commands or tool arguments, triggering catastrophic command-injection failures or shell syntax errors.

**WHEN TO APPLY**:
Apply to any chat template compilation, tokenizer configuration export, and inference streaming API integration where models generate structured CoT alongside executable tool invocations.

**VERIFIED IMPLEMENTATION PATTERN**:
```python
import re
from typing import Generator, Tuple, Optional

class AgentThoughtStreamFilter:
    """
    State machine that processes streaming token chunks, cleanly intercepting
    and segregating reasoning (<thought>...</thought>) from executable commands.
    Prevents partial tag emission and token fragmentation hazards.
    """
    def __init__(self):
        self._buffer: str = ""
        self._in_thought: bool = False
        self._thought_open = "<thought>"
        self._thought_close = "</thought>"

    def process_token(self, delta_text: str) -> Generator[Tuple[str, str], None, None]:
        """
        Yields tuples of (channel, text_chunk), where channel is 'THOUGHT' or 'OUTPUT'.
        """
        self._buffer += delta_text

        while self._buffer:
            if not self._in_thought:
                # Check if buffer starts thought tag or might be a prefix of thought tag
                if self._thought_open in self._buffer:
                    pre_tag, post_tag = self._buffer.split(self._thought_open, 1)
                    if pre_tag:
                        yield ("OUTPUT", pre_tag)
                    self._in_thought = True
                    self._buffer = post_tag
                elif any(self._thought_open.startswith(self._buffer[i:]) for i in range(len(self._buffer))):
                    # Potential partial tag match at end of buffer: hold and wait for next token
                    break
                else:
                    # No tags present, yield entire buffer
                    yield ("OUTPUT", self._buffer)
                    self._buffer = ""
            else:

## Quality Gate Validation Dimensions
```json
{
  "validator_version": "0.1.0",
  "validated_at": "2026-12-30T09:11:10.692Z",
  "decision": "REJECT",
  "decision_reason": "Rejected fail-closed: MISSING_SOURCE_URI: Knowledge has no source URL or locator; NO_EVIDENCE_RECORDS: Knowledge item has zero associated evidence records",
  "recommended_action": "REJECT_FAIL_CLOSED",
  "confidence_score": 0,
  "confidence_justification": "Evaluated across 7 dimensions (Score: 0%). Source=FAIL (UNTRUSTED_EXTERNAL), Evidence=WARN (0 effective sources), Correctness=PASS, Reusability=PASS, Completeness=PASS, Freshness=WARN, Conflict=PASS.",
  "item": {
    "id": "cand-1798621870692",
    "title": "Thinking Tag Boundary & Tokenizer Streaming Guard",
    "category": "ENGINEERING_PATTERN",
    "domain": "ARCHITECTURE",
    "source_id": "hf-unsloth-flint-gguf-learnings",
    "source_uri": "",
    "source_version": "HEAD",
    "content_hash": "ac0945c13d8b9a48dffcab0e64b6ad0181871c449361688da97447a900ecdb32"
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
        "Harvested/verified timestamp recorded: 2026-12-30T09:11:10.692Z"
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
  "auth_token": "e5e85b55401b571167957cdfaced21b9fe4c5b9abbece337ede0774f12b713dd"
}
```

## Remediation Checklist to Enable Promotion
- [ ] Verify empirical reproducibility on isolated sandbox fixture.
- [ ] Add missing implementation code block or negative constraint.
- [ ] Authorize human signature token if targeting Core laws or Domain M.
