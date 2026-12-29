# Candidate Directive: [CD-XL41] add response delay to corrected age value

<!-- PROVENANCE_START
{
  "source_repository": "nodejs/undici",
  "source_url": "https://github.com/nodejs/undici",
  "source_version": "b749f194",
  "license": "MIT",
  "timestamp": "2026-12-29T12:08:57.121Z",
  "ai_provider": "zero-clone-structural-synthesizer",
  "generator_version": "2.0.0-universal",
  "learning_id": "learn-github-nodejs-undici",
  "canonical_classification": "candidate_directive"
}
PROVENANCE_END -->
> **Provenance**: Harvested from [nodejs/undici](https://github.com/nodejs/undici) (Revision: `b749f194`).  
> **License**: MIT | **Timestamp**: `2026-12-29T12:08:57.121Z`  
> **Learning ID**: `learn-github-nodejs-undici`


## Lifecycle Status
- **Current Status**: `STAGED_FOR_REVIEW`
- **Rejection / Holding Reason**: Quarantined for review: Incomplete rule definition or ungrounded evidence ()
- **Retry Eligibility**: `YES`
- **Candidate Domain**: Domain H

## Original Learning Payload (100% Preserved)
**RULE**:
When implementing operations in `lib/handler/cache-handler.js`, engineers MUST enforce rigorous boundary validation, safe state transitions, and memory/concurrency invariants as established by production defect remediation in nodejs/undici. All inputs crossing module boundaries must be explicitly verified before state persistence.

**WHY**:
Prevents defects observed in production commit `c0b7e00b`: cache): add response delay to corrected age value. Unvalidated execution paths cause runtime exceptions, race conditions, and silent state corruption under concurrent workloads.

**WHEN TO APPLY**:
Subsystems managing JavaScript data structures, boundary deserialization, API parsing, or resource lifecycles matching `lib/handler/cache-handler.js`.

**VERIFIED IMPLEMENTATION PATTERN**:
```javascript
// Verified production-grade fix pattern:
  /**
   * Time the request was sent, used for the response_delay term of RFC 9111's
   * corrected_age_value. Reset on every onRequestStart so a retried or redirected
   * request measures its own delay rather than the first attempt's.
   *
   * @type {number | undefined}
   */
  #requestTime

    this.#requestTime = Date.now()

    // https://www.rfc-editor.org/rfc/rfc9111.html#section-4.2.3
    //   response_time       = now
    //   request_time        = when this request was sent
    //   response_delay      = response_time - request_time
    //   corrected_age_value = age_value + response_delay
    // where age_value is 0 if there is no Age header. The delay matters because the
    // Age the origin reported was already stale by the time it reached us. Without
    // the correction a response that took several seconds to arrive is stored as
    // that much younger than it really is, and a cache near its freshness boundary
    // serves it past expiry.
    const responseDelay = this.#requestTime !== undefined ? Math.max(0, now - this.#requestTime) : 0
    const correctedAgeValue = (resAge ?? 0) + responseDelay
    const currentAge = Math.max(apparentAge, correctedAgeValue)
```

**NEGATIVE CONSTRAINT**:
```javascript
// Induced defect failure mode:
    const currentAge = Math.max(apparentAge, resAge ?? 0)
```

**VERIFICATION METHOD**:
Automated regression test asserting that input states reproducing defect `c0b7e00b` are properly handled with clean fallback behavior.

## Quality Gate Validation Dimensions
```json
{
  "validator_version": "0.1.0",
  "validated_at": "2026-12-29T12:08:57.119Z",
  "decision": "NEEDS_REVIEW",
  "decision_reason": "Quarantined for review: Incomplete rule definition or ungrounded evidence ()",
  "recommended_action": "QUARANTINE_FOR_REVIEW",
  "confidence_score": 0.71,
  "confidence_justification": "Evaluated across 7 dimensions (Score: 71%). Source=PASS (TIER_2_OFFICIAL_ECOSYSTEM), Evidence=FAIL (0 effective sources), Correctness=PASS, Reusability=PASS, Completeness=PASS, Freshness=WARN, Conflict=PASS.",
  "item": {
    "id": "cand-1798546137119",
    "title": "add response delay to corrected age value",
    "category": "ENGINEERING_PATTERN",
    "domain": "ARCHITECTURE",
    "source_id": "nodejs/undici",
    "source_uri": "https://github.com/nodejs/undici",
    "source_version": "HEAD",
    "content_hash": "aeefa3579a452a1a0b8b8fbfde50d1ed88d7f938ece4243c01e221357ef139e4"
  },
  "evidence_fingerprint": "5c7fbcc97293e38f",
  "dimensions": {
    "source_reliability": {
      "status": "PASS",
      "score": 0.75,
      "tier": "TIER_2_OFFICIAL_ECOSYSTEM",
      "findings": [],
      "details": [
        "Source belongs to recognized official ecosystem (TIER_2_OFFICIAL_ECOSYSTEM)",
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
        "Harvested/verified timestamp recorded: 2026-12-29T12:08:57.119Z"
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
  "auth_token": "e61ac53fe4324ddf28121c3fdfc3af482f95f4a6a4461e5c25707b7968fcda32"
}
```

## Remediation Checklist to Enable Promotion
- [ ] Verify empirical reproducibility on isolated sandbox fixture.
- [ ] Add missing implementation code block or negative constraint.
- [ ] Authorize human signature token if targeting Core laws or Domain M.
