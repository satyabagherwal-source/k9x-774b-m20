# Candidate Directive: [CD-RYC5] Multi-Turn Tool Interaction Strict Terminal Output Clamping

<!-- PROVENANCE_START
{
  "source_repository": "hf-microsoft-frognano-4b-2609-learnings",
  "source_url": "unknown",
  "source_version": "HEAD",
  "license": "Open-Source",
  "timestamp": "2026-12-14T09:05:32.893Z",
  "ai_provider": "universal-multi-artifact-distributor",
  "generator_version": "2.0.0-universal",
  "learning_id": "LEARN-EVO-hf-microsoft-frognano-4b-2609-learnings",
  "canonical_classification": "candidate_directive"
}
PROVENANCE_END -->
> **Provenance**: Harvested from [hf-microsoft-frognano-4b-2609-learnings](unknown) (Revision: `HEAD`).  
> **License**: Open-Source | **Timestamp**: `2026-12-14T09:05:32.893Z`  
> **Learning ID**: `LEARN-EVO-hf-microsoft-frognano-4b-2609-learnings`


## Lifecycle Status
- **Current Status**: `QUARANTINED_REJECT`
- **Rejection / Holding Reason**: Rejected fail-closed: MISSING_SOURCE_URI: Knowledge has no source URL or locator; NO_EVIDENCE_RECORDS: Knowledge item has zero associated evidence records
- **Retry Eligibility**: `YES`
- **Candidate Domain**: Domain G

## Original Learning Payload (100% Preserved)
**RULE**:
Autonomous agents executing in local command-line or bash environments MUST enforce a dual-stage truncation and bounded streaming buffer on stdout/stderr before re-ingesting tool outputs into the agent context window. Tool responses MUST NOT exceed a predefined token/byte budget (e.g., 8,192 tokens / 32 KB), and MUST retain both head and tail slices while inserting an explicit structural truncation marker with byte offset metadata.

**WHY**:
In multi-turn autonomous coding harnesses (such as the Leaf harness), repository commands (e.g., `git log`, `find .`, `pytest -v`, `npm test`) frequently emit multi-megabyte log bursts. Ingesting unbounded outputs into a 131K context window:
1. Causes immediate KV-cache eviction or memory fragmentation out-of-memory (OOM).
2. Pushes critical system instructions and earlier file state diffs outside the attention receptive field.
3. Obscures actual compiler failure lines (typically located at the bottom of the log) if head-only truncation is used, or ignores command invocation diagnostics if tail-only truncation is used.

**WHEN TO APPLY**:
All tool execution wrappers, subprocess orchestrators, and containerized bash execution environments interfacing with LLM agents.

**VERIFIED IMPLEMENTATION PATTERN**:
```python
from dataclasses import dataclass

@dataclass(frozen=True)
class TruncatedExecutionResult:
    stdout: str
    stderr: str
    exit_code: int
    was_truncated: bool
    original_byte_count: int

def sanitize_and_clamp_terminal_output(
    raw_stdout: bytes,
    raw_stderr: bytes,
    exit_code: int,
    max_bytes: int = 32_768, # 32 KB upper ceiling (~8k tokens)
    head_ratio: float = 0.33
) -> TruncatedExecutionResult:
    combined_raw = raw_stdout + (b"\n[STDERR]\n" + raw_stderr if raw_stderr else b"")
    total_len = len(combined_raw)

    if total_len <= max_bytes:
        return TruncatedExecutionResult(
            stdout=combined_raw.decode("utf-8", errors="replace"),
            stderr="",
            exit_code=exit_code,
            was_truncated=False,
            original_byte_count=total_len
        )

    head_bytes = int(max_bytes * head_ratio)
    tail_bytes = max_bytes - head_bytes

    head_chunk = combined_raw[:head_bytes].decode("utf-8", errors="replace")
    tail_chunk = combined_raw[-tail_bytes:].decode("utf-8", errors="replace")

## Quality Gate Validation Dimensions
```json
{
  "validator_version": "0.1.0",
  "validated_at": "2026-12-14T09:05:33.077Z",
  "decision": "REJECT",
  "decision_reason": "Rejected fail-closed: MISSING_SOURCE_URI: Knowledge has no source URL or locator; NO_EVIDENCE_RECORDS: Knowledge item has zero associated evidence records",
  "recommended_action": "REJECT_FAIL_CLOSED",
  "confidence_score": 0,
  "confidence_justification": "Evaluated across 7 dimensions (Score: 0%). Source=FAIL (UNTRUSTED_EXTERNAL), Evidence=WARN (0 effective sources), Correctness=PASS, Reusability=PASS, Completeness=PASS, Freshness=WARN, Conflict=PASS.",
  "item": {
    "id": "cand-1797239133077",
    "title": "Multi-Turn Tool Interaction Strict Terminal Output Clamping",
    "category": "ENGINEERING_PATTERN",
    "domain": "ARCHITECTURE",
    "source_id": "hf-microsoft-frognano-4b-2609-learnings",
    "source_uri": "",
    "source_version": "HEAD",
    "content_hash": "8858ddc275e5613f2389ff6d0494def76dd5fe463b67c5664f28d5a3e833525a"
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
        "Harvested/verified timestamp recorded: 2026-12-14T09:05:33.077Z"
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
  "auth_token": "d1c06a7e2743bc55440cf1c996bc2827a448ae8478c96db82aa1b3ea6c557fd1"
}
```

## Remediation Checklist to Enable Promotion
- [ ] Verify empirical reproducibility on isolated sandbox fixture.
- [ ] Add missing implementation code block or negative constraint.
- [ ] Authorize human signature token if targeting Core laws or Domain M.
