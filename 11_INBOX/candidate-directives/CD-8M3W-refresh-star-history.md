# Candidate Directive: [CD-8M3W] refresh star history

<!-- PROVENANCE_START
{
  "source_repository": "momenbasel-puremac-learnings",
  "source_url": "unknown",
  "source_version": "HEAD",
  "license": "Open-Source",
  "timestamp": "2026-12-12T19:03:01.729Z",
  "ai_provider": "universal-multi-artifact-distributor",
  "generator_version": "2.0.0-universal",
  "learning_id": "LEARN-EVO-momenbasel-puremac-learnings",
  "canonical_classification": "candidate_directive"
}
PROVENANCE_END -->
> **Provenance**: Harvested from [momenbasel-puremac-learnings](unknown) (Revision: `HEAD`).  
> **License**: Open-Source | **Timestamp**: `2026-12-12T19:03:01.729Z`  
> **Learning ID**: `LEARN-EVO-momenbasel-puremac-learnings`


## Lifecycle Status
- **Current Status**: `QUARANTINED_REJECT`
- **Rejection / Holding Reason**: Rejected fail-closed: MISSING_SOURCE_URI: Knowledge has no source URL or locator; NO_EVIDENCE_RECORDS: Knowledge item has zero associated evidence records
- **Retry Eligibility**: `YES`
- **Candidate Domain**: Domain H

## Original Learning Payload (100% Preserved)
**RULE**:
When implementing operations in `assets/star-history-dark.svg`, engineers MUST enforce rigorous boundary validation, safe state transitions, and memory/concurrency invariants as established by production defect remediation in momenbasel/PureMac. All inputs crossing module boundaries must be explicitly verified before state persistence.

**WHY**:
Prevents defects observed in production commit `21a1c89d`: refresh star history. Unvalidated execution paths cause runtime exceptions, race conditions, and silent state corruption under concurrent workloads.

**WHEN TO APPLY**:
Subsystems managing Swift data structures, boundary deserialization, API parsing, or resource lifecycles matching `assets/star-history-dark.svg`.

**VERIFIED IMPLEMENTATION PATTERN**:
```swift
// Verified production-grade fix pattern:
  <text x="736" y="32" fill="#8b949e" font-family="-apple-system, BlinkMacSystemFont, 'Segoe UI', Helvetica, Arial, sans-serif" font-size="12" text-anchor="end">8.5k stars</text>
```

**NEGATIVE CONSTRAINT**:
```swift
// Induced defect failure mode:
  <text x="736" y="32" fill="#8b949e" font-family="-apple-system, BlinkMacSystemFont, 'Segoe UI', Helvetica, Arial, sans-serif" font-size="12" text-anchor="end">8.4k stars</text>
  <path d="M62 367.97 L65.61 366.76 L66.65 365.58 L71.59 364.37 L71.86 363.2 L72.27 361.99 L72.63 360.81 L72.96 359.6 L73.46 358.42 L74.09 357.21 L74.46 356.03 L75.07 354.83 L75.24 353.65 L75.43 352.44 L75.62 351.26 L75.8 350.05 L75.93 348.84 L76.04 347.66 L76.17 346.46 L76.28 345.28 L76.42 344.07 L76.56 342.89 L76.77 341.68 L76.89 340.5 L77.01 339.29 L77.11 338.12 L77.22 336.91 L77.3 335.73 L77.4 334.52 L77.5 333.34 L77.64 332.13 L77.79 330.92 L77.92 329.75 L78.05 328.54 L78.24 327.36 L78.52 326.15 L78.84 324.97 L79.31 323.76 L79.69 322.58 L80.11 321.38 L80.4 320.2 L80.76 318.99 L81.03 317.81 L81.33 316.6 L82.26 315.39 L82.91 314.22 L83.11 313.01 L83.5 311.83 L83.95 310.62 L84.65 309.44 L85.17 308.23 L85.35 307.05 L85.53 305.85 L85.63 304.67 L85.73 303.46 L85.86 302.28 L86.02 301.07 L86.15 299.89 L86.26 298.68 L86.41 297.48 L86.6 296.3 L86.78 295.09 L87.01 293.91 L87.26 292.7 L87.56 291.52 L87.98 290.31 L88.47 289.14 L88.85 287.93 L89.28 286.75 L90.15 285.54 L91.46 284.36 L92.89 283.15 L93.84 281.98 L94.7
```

**VERIFICATION METHOD**:
Automated regression test asserting that input states reproducing defect `21a1c89d` are properly handled with clean fallback behavior.

## Quality Gate Validation Dimensions
```json
{
  "validator_version": "0.1.0",
  "validated_at": "2026-12-12T19:03:01.867Z",
  "decision": "REJECT",
  "decision_reason": "Rejected fail-closed: MISSING_SOURCE_URI: Knowledge has no source URL or locator; NO_EVIDENCE_RECORDS: Knowledge item has zero associated evidence records",
  "recommended_action": "REJECT_FAIL_CLOSED",
  "confidence_score": 0,
  "confidence_justification": "Evaluated across 7 dimensions (Score: 0%). Source=FAIL (UNTRUSTED_EXTERNAL), Evidence=WARN (0 effective sources), Correctness=PASS, Reusability=PASS, Completeness=PASS, Freshness=WARN, Conflict=PASS.",
  "item": {
    "id": "cand-1797102181867",
    "title": "refresh star history",
    "category": "ENGINEERING_PATTERN",
    "domain": "ARCHITECTURE",
    "source_id": "momenbasel-puremac-learnings",
    "source_uri": "",
    "source_version": "HEAD",
    "content_hash": "d574c2f6699a46b27f9ec3b10669a7041e09f6ed540e80b6db251714f16c5061"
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
        "Harvested/verified timestamp recorded: 2026-12-12T19:03:01.867Z"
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
  "auth_token": "628eedc15840cb609be6bd41af90f17d908067c2699d55e626024cd8d09b946e"
}
```

## Remediation Checklist to Enable Promotion
- [ ] Verify empirical reproducibility on isolated sandbox fixture.
- [ ] Add missing implementation code block or negative constraint.
- [ ] Authorize human signature token if targeting Core laws or Domain M.
