# Candidate Directive: [CD-Y8EO] the debug date preview also shows the year recap, with made-up numbers

<!-- PROVENANCE_START
{
  "source_repository": "Louis-CFM/coucou",
  "source_url": "https://github.com/Louis-CFM/coucou",
  "source_version": "5ddc932d",
  "license": "MIT",
  "timestamp": "2026-12-29T09:21:29.616Z",
  "ai_provider": "zero-clone-structural-synthesizer",
  "generator_version": "2.0.0-universal",
  "learning_id": "learn-github-louis-cfm-coucou",
  "canonical_classification": "candidate_directive"
}
PROVENANCE_END -->
> **Provenance**: Harvested from [Louis-CFM/coucou](https://github.com/Louis-CFM/coucou) (Revision: `5ddc932d`).  
> **License**: MIT | **Timestamp**: `2026-12-29T09:21:29.616Z`  
> **Learning ID**: `learn-github-louis-cfm-coucou`


## Lifecycle Status
- **Current Status**: `STAGED_FOR_REVIEW`
- **Rejection / Holding Reason**: Quarantined for review: Incomplete rule definition or ungrounded evidence ()
- **Retry Eligibility**: `YES`
- **Candidate Domain**: Domain G

## Original Learning Payload (100% Preserved)
**RULE**:
When implementing operations in `android/app/src/debug/kotlin/com/coucou/android/app/DatePreviewReceiver.kt`, engineers MUST enforce rigorous boundary validation, safe state transitions, and memory/concurrency invariants as established by production defect remediation in Louis-CFM/coucou. All inputs crossing module boundaries must be explicitly verified before state persistence.

**WHY**:
Prevents defects observed in production commit `b072db23`: android: the debug date preview also shows the year recap, with made-up numbers. Unvalidated execution paths cause runtime exceptions, race conditions, and silent state corruption under concurrent workloads.

**WHEN TO APPLY**:
Subsystems managing Swift data structures, boundary deserialization, API parsing, or resource lifecycles matching `android/app/src/debug/kotlin/com/coucou/android/app/DatePreviewReceiver.kt`.

**VERIFIED IMPLEMENTATION PATTERN**:
```swift
// Verified production-grade fix pattern:
 * A date from 29 December to 5 January also shows the year's recap, with made-up numbers.
 *
        (context.applicationContext as CoucouApp).model.preview(at, at?.let { sampleRecap(it.toLocalDate()) })
    }

    /** The recap as it could look on [date], or null outside its days. The numbers are invented and are never saved. */
    private fun sampleRecap(date: java.time.LocalDate): com.coucou.android.core.YearTotals? {
        val year = when {
            date.monthValue == 12 && date.dayOfMonth >= 29 -> date.year
            date.monthValue == 1 && date.dayOfMonth <= 5 -> date.year - 1
            else -> return null
        }
        val agents = mapOf("integration_claude" to 812, "agent_codex" to 271, "agent_gemini" to 164)
        return com.coucou.android.core.YearTotals(year, java.time.LocalDate.of(year, 1, 1), 1247, 3480, 96, agents)
```

**NEGATIVE CONSTRAINT**:
```swift
// Induced defect failure mode:
        (context.applicationContext as CoucouApp).model.preview(at)
```

**VERIFICATION METHOD**:
Automated regression test asserting that input states reproducing defect `b072db23` are properly handled with clean fallback behavior.

## Quality Gate Validation Dimensions
```json
{
  "validator_version": "0.1.0",
  "validated_at": "2026-12-29T09:21:29.614Z",
  "decision": "NEEDS_REVIEW",
  "decision_reason": "Quarantined for review: Incomplete rule definition or ungrounded evidence ()",
  "recommended_action": "QUARANTINE_FOR_REVIEW",
  "confidence_score": 0.69,
  "confidence_justification": "Evaluated across 7 dimensions (Score: 69%). Source=PASS (TIER_3_COMMUNITY_OPEN), Evidence=FAIL (0 effective sources), Correctness=PASS, Reusability=PASS, Completeness=PASS, Freshness=WARN, Conflict=PASS.",
  "item": {
    "id": "cand-1798536089614",
    "title": "the debug date preview also shows the year recap, with made-up numbers",
    "category": "ENGINEERING_PATTERN",
    "domain": "ARCHITECTURE",
    "source_id": "Louis-CFM/coucou",
    "source_uri": "https://github.com/Louis-CFM/coucou",
    "source_version": "HEAD",
    "content_hash": "d53993f3da326aaa8020c06ed233aa6d7bf07c4304cf898768d1273a348812a4"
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
        "Harvested/verified timestamp recorded: 2026-12-29T09:21:29.614Z"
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
  "auth_token": "3ad2a688c9926bc0507036bbe8adea2c967c3203c3bf4d1dbb84303753e18c84"
}
```

## Remediation Checklist to Enable Promotion
- [ ] Verify empirical reproducibility on isolated sandbox fixture.
- [ ] Add missing implementation code block or negative constraint.
- [ ] Authorize human signature token if targeting Core laws or Domain M.
