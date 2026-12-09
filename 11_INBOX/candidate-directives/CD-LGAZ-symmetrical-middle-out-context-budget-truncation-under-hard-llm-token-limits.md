# Candidate Directive: [CD-LGAZ] Symmetrical Middle-Out Context Budget Truncation Under Hard LLM Token Limits

<!-- PROVENANCE_START
{
  "source_repository": "pulumi/pulumi",
  "source_url": "https://github.com/pulumi/pulumi",
  "source_version": "357c0573",
  "license": "Apache-2.0",
  "timestamp": "2026-12-09T08:38:08.843Z",
  "ai_provider": "google-gemini-cloud-agent",
  "generator_version": "2.0.0-universal",
  "learning_id": "learn-github-pulumi-pulumi",
  "canonical_classification": "candidate_directive"
}
PROVENANCE_END -->
> **Provenance**: Harvested from [pulumi/pulumi](https://github.com/pulumi/pulumi) (Revision: `357c0573`).  
> **License**: Apache-2.0 | **Timestamp**: `2026-12-09T08:38:08.843Z`  
> **Learning ID**: `learn-github-pulumi-pulumi`


## Lifecycle Status
- **Current Status**: `STAGED_FOR_REVIEW`
- **Rejection / Holding Reason**: Quarantined for review: Incomplete rule definition or ungrounded evidence ()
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

func BrokenMiddleOut(content string, maxChars int) string {
    // Off-by-one and negative index slice panic risk:
    notice := "... (truncated) ..."
    half := (maxChars - len(notice)) / 2
    // If maxChars < len(notice), half is negative -> panic: runtime error: slice bounds out of range
    return content[:half] + notice + content[len(content)-half:]
}
```

**VERIFICATION METHOD**:
Execute property-based table tests covering all edge boundaries: `maxChars = 0`, `maxChars = 1`, `maxChars = len(notice) - 1`, `maxChars = len(notice)`, `maxChars = len(notice) + 1`, and `maxChars > len(content)`. Assert `len(result) <= maxChars` holds true for all inputs.

---

## Quality Gate Validation Dimensions
```json
{
  "validator_version": "0.1.0",
  "validated_at": "2026-12-09T08:38:08.843Z",
  "decision": "NEEDS_REVIEW",
  "decision_reason": "Quarantined for review: Incomplete rule definition or ungrounded evidence ()",
  "recommended_action": "QUARANTINE_FOR_REVIEW",
  "confidence_score": 0.69,
  "confidence_justification": "Evaluated across 7 dimensions (Score: 69%). Source=PASS (TIER_3_COMMUNITY_OPEN), Evidence=FAIL (0 effective sources), Correctness=PASS, Reusability=PASS, Completeness=PASS, Freshness=WARN, Conflict=PASS.",
  "item": {
    "id": "cand-1796805488843",
    "title": "Symmetrical Middle-Out Context Budget Truncation Under Hard LLM Token Limits",
    "category": "ENGINEERING_PATTERN",
    "domain": "ARCHITECTURE",
    "source_id": "pulumi/pulumi",
    "source_uri": "https://github.com/pulumi/pulumi",
    "source_version": "HEAD",
    "content_hash": "e78f06610f32e6eb8c8b75e8d5fbf247b2eefdb45a5867fa24756bb93813a2c1"
  },
  "evidence_fingerprint": "5c7fbcc97293e38f",
  "dimensions": {
    "source_reliability": {
      "status": "PASS",
      "score": 0.6,
      "tier": "TIER_3_COMMUNITY_OPEN",
      "findings": [],
      "details": [
        "Source originates from community open repository",
        "Source version unpinned (HEAD), subject to upstream drift",
        "Cryptographic SHA-256 payload integrity hash present"
      ]
    },
    "evidence_quality": {
      "status": "FAIL",
      "score": 0,
      "corroboration_tier": "INDEPENDENCE_UNVERIFIED",
      "effective_sources": 0,
      "direct_evidence_ratio": 0,
      "findings": [],
      "details": [
        "Direct empirical evidence ratio: 0% (0/5)",
        "Evidence-to-claim lexical alignment: 0%"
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
        "Harvested/verified timestamp recorded: 2026-12-09T08:38:08.843Z"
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
    "Empirical evidence records"
  ],
  "limitations": [
    "Staleness risk: MEDIUM"
  ],
  "evidence_references": [
    "EVID-UNSPECIFIED",
    "EVID-UNSPECIFIED",
    "EVID-UNSPECIFIED",
    "EVID-UNSPECIFIED",
    "EVID-UNSPECIFIED"
  ],
  "auth_token": "b937c8bfc7084b7fa944c920802a2d6f1491415c294b428e4e8e8a1730040b83"
}
```

## Remediation Checklist to Enable Promotion
- [ ] Verify empirical reproducibility on isolated sandbox fixture.
- [ ] Add missing implementation code block or negative constraint.
- [ ] Authorize human signature token if targeting Core laws or Domain M.
