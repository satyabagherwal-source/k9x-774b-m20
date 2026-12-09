# Candidate Directive: [CD-QCFO] Symmetrical Middle-Out Context Budget Truncation Under Hard LLM Token Limits

<!-- PROVENANCE_START
{
  "source_repository": "pulumi-pulumi-learnings",
  "source_url": "unknown",
  "source_version": "HEAD",
  "license": "Open-Source",
  "timestamp": "2026-12-09T08:41:56.979Z",
  "ai_provider": "universal-multi-artifact-distributor",
  "generator_version": "2.0.0-universal",
  "learning_id": "LEARN-EVO-pulumi-pulumi-learnings",
  "canonical_classification": "candidate_directive"
}
PROVENANCE_END -->
> **Provenance**: Harvested from [pulumi-pulumi-learnings](unknown) (Revision: `HEAD`).  
> **License**: Open-Source | **Timestamp**: `2026-12-09T08:41:56.979Z`  
> **Learning ID**: `LEARN-EVO-pulumi-pulumi-learnings`


## Lifecycle Status
- **Current Status**: `QUARANTINED_REJECT`
- **Rejection / Holding Reason**: Rejected fail-closed: MISSING_SOURCE_URI: Knowledge has no source URL or locator; NO_EVIDENCE_RECORDS: Knowledge item has zero associated evidence records
- **Retry Eligibility**: `YES`
- **Candidate Domain**: Domain G

## Original Learning Payload (100% Preserved)
**RULE**:
When serializing unstructured execution traces, logs, or state snapshots for agentic LLM consumption with strict prompt-budget constraints, input string truncation MUST operate symmetrically via middle-out excision. The truncation routine MUST retain initial diagnostic context (preambles, initialization sequences) and trailing execution status (exit codes, panic traces, summary diffs), while excising internal repetitions. If available length is less than or equal to the excision sentinel size, it MUST cleanly truncate from index 0 without allocating or panicking.

**WHY**:
Infrastructure deployment logs and AST diffs concentrate error signatures at the beginning (command invocation, configuration parsing) and at the very end (stack traces, exit status lines). Standard head-truncation drops root cause configurations; tail-truncation drops the terminal panic or failure boundary. Middle-out excision preserves root causes and final failure states while dropping repetitive loop iterations and intermediate streaming outputs.

**WHEN TO APPLY**:
Context preparation layers, LLM agent tool call summaries, chat-based incident diagnostic systems, and error reporter payload serializers.

**VERIFIED IMPLEMENTATION PATTERN**:
```go
const TruncationNotice = "\n... (content truncated) ...\n"

// TruncateWithMiddleOut symmetrically truncates content preserving head and tail
func TruncateWithMiddleOut(content string, maxChars int) string {
    if len(content) <= maxChars {
        return content
    }

    noticeLen := len(TruncationNotice)
    if maxChars <= noticeLen {
        if maxChars <= 0 {
            return ""
        }
        return content[:maxChars]
    }

    remaining := maxChars - noticeLen
    startLen := (remaining + 1) / 2
    endLen := remaining / 2

    var builder strings.Builder
    builder.Grow(maxChars)
    builder.WriteString(content[:startLen])
    builder.WriteString(TruncationNotice)
    builder.WriteString(content[len(content)-endLen:])

    return builder.String()
}
```

**NEGATIVE CONSTRAINT**:
```go
// ANTI-PATTERN: Blind prefix/suffix truncation or out-of-bounds slice indexing
func BlindTruncate(content string, maxChars int) string {
    // Drops stack trace at the end:
    return content[:maxChars] // PANICS if maxChars > len(content) or rune boundary broken!
}

## Quality Gate Validation Dimensions
```json
{
  "validator_version": "0.1.0",
  "validated_at": "2026-12-09T08:41:57.107Z",
  "decision": "REJECT",
  "decision_reason": "Rejected fail-closed: MISSING_SOURCE_URI: Knowledge has no source URL or locator; NO_EVIDENCE_RECORDS: Knowledge item has zero associated evidence records",
  "recommended_action": "REJECT_FAIL_CLOSED",
  "confidence_score": 0,
  "confidence_justification": "Evaluated across 7 dimensions (Score: 0%). Source=FAIL (UNTRUSTED_EXTERNAL), Evidence=WARN (0 effective sources), Correctness=PASS, Reusability=PASS, Completeness=PASS, Freshness=WARN, Conflict=PASS.",
  "item": {
    "id": "cand-1796805717107",
    "title": "Symmetrical Middle-Out Context Budget Truncation Under Hard LLM Token Limits",
    "category": "ENGINEERING_PATTERN",
    "domain": "ARCHITECTURE",
    "source_id": "pulumi-pulumi-learnings",
    "source_uri": "",
    "source_version": "HEAD",
    "content_hash": "928b1dbab6d1ff4888998889c9a331a07b9d9db89d06f5b7f31a694c3231ea21"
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
        "Harvested/verified timestamp recorded: 2026-12-09T08:41:57.107Z"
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
  "auth_token": "4ee890aa02b0d1ff602a6f26ecec00485f01a190c933e8798ff8b1bb73d34cdf"
}
```

## Remediation Checklist to Enable Promotion
- [ ] Verify empirical reproducibility on isolated sandbox fixture.
- [ ] Add missing implementation code block or negative constraint.
- [ ] Authorize human signature token if targeting Core laws or Domain M.
