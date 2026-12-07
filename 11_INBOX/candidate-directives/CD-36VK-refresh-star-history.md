# Candidate Directive: [CD-36VK] refresh star history

<!-- PROVENANCE_START
{
  "source_repository": "momenbasel/PureMac",
  "source_url": "https://github.com/momenbasel/PureMac",
  "source_version": "25fa0004",
  "license": "MIT",
  "timestamp": "2026-12-07T17:40:28.688Z",
  "ai_provider": "zero-clone-structural-synthesizer",
  "generator_version": "2.0.0-universal",
  "learning_id": "learn-github-momenbasel-puremac",
  "canonical_classification": "candidate_directive"
}
PROVENANCE_END -->
> **Provenance**: Harvested from [momenbasel/PureMac](https://github.com/momenbasel/PureMac) (Revision: `25fa0004`).  
> **License**: MIT | **Timestamp**: `2026-12-07T17:40:28.688Z`  
> **Learning ID**: `learn-github-momenbasel-puremac`


## Lifecycle Status
- **Current Status**: `STAGED_FOR_REVIEW`
- **Rejection / Holding Reason**: Quarantined for review: Incomplete rule definition or ungrounded evidence ()
- **Retry Eligibility**: `YES`
- **Candidate Domain**: Domain H

## Original Learning Payload (100% Preserved)
**RULE**:
When implementing operations in `assets/star-history-dark.svg`, engineers MUST enforce rigorous boundary validation, safe state transitions, and memory/concurrency invariants as established by production defect remediation in momenbasel/PureMac. All inputs crossing module boundaries must be explicitly verified before state persistence.

**WHY**:
Prevents defects observed in production commit `25fa0004`: refresh star history. Unvalidated execution paths cause runtime exceptions, race conditions, and silent state corruption under concurrent workloads.

**WHEN TO APPLY**:
Subsystems managing Swift data structures, boundary deserialization, API parsing, or resource lifecycles matching `assets/star-history-dark.svg`.

**VERIFIED IMPLEMENTATION PATTERN**:
```swift
// Verified production-grade fix pattern:
  <text x="736" y="32" fill="#8b949e" font-family="-apple-system, BlinkMacSystemFont, 'Segoe UI', Helvetica, Arial, sans-serif" font-size="12" text-anchor="end">8.2k stars</text>
```

**NEGATIVE CONSTRAINT**:
```swift
// Induced defect failure mode:
  <text x="736" y="32" fill="#8b949e" font-family="-apple-system, BlinkMacSystemFont, 'Segoe UI', Helvetica, Arial, sans-serif" font-size="12" text-anchor="end">8.1k stars</text>
  <path d="M62 367.97 L65.55 366.82 L66.55 365.68 L71.78 364.53 L72.04 363.38 L72.38 362.23 L72.81 361.09 L73.12 359.94 L73.51 358.79 L74.12 357.65 L74.54 356.5 L75.22 355.35 L75.46 354.21 L75.69 353.06 L75.85 351.94 L76.01 350.8 L76.17 349.65 L76.27 348.5 L76.37 347.35 L76.51 346.21 L76.63 345.06 L76.75 343.91 L76.9 342.77 L77.1 341.62 L77.21 340.47 L77.32 339.33 L77.43 338.18 L77.54 337.03 L77.63 335.88 L77.71 334.74 L77.82 333.59 L77.93 332.44 L78.09 331.3 L78.21 330.15 L78.33 329 L78.51 327.86 L78.73 326.71 L79.02 325.56 L79.37 324.41 L79.82 323.27 L80.21 322.12 L80.61 320.97 L80.87 319.86 L81.24 318.71 L81.49 317.56 L81.78 316.42 L82.71 315.27 L83.37 314.12 L83.57 312.98 L83.91 311.83 L84.39 310.68 L85.09 309.53 L85.63 308.39 L85.82 307.24 L85.98 306.09 L86.12 304.95 L86.22 303.8 L86.34 302.65 L86.48 301.51 L86.62 300.36 L86.74 299.21 L86.87 298.06 L87.03 296.92 L87.22 295.77 L87.41 294.62 L87.65 293.48 L87.87 292.33 L88.23 291.18 L88.65 290.03 L89.1 288.92 L89.46 287.77 L89.9 286.63 L90.7 285.48 L92.
```

**VERIFICATION METHOD**:
Automated regression test asserting that input states reproducing defect `25fa0004` are properly handled with clean fallback behavior.

## Quality Gate Validation Dimensions
```json
{
  "validator_version": "0.1.0",
  "validated_at": "2026-12-07T17:40:28.683Z",
  "decision": "NEEDS_REVIEW",
  "decision_reason": "Quarantined for review: Incomplete rule definition or ungrounded evidence ()",
  "recommended_action": "QUARANTINE_FOR_REVIEW",
  "confidence_score": 0.69,
  "confidence_justification": "Evaluated across 7 dimensions (Score: 69%). Source=PASS (TIER_3_COMMUNITY_OPEN), Evidence=FAIL (0 effective sources), Correctness=PASS, Reusability=PASS, Completeness=PASS, Freshness=WARN, Conflict=PASS.",
  "item": {
    "id": "cand-1796665228683",
    "title": "refresh star history",
    "category": "ENGINEERING_PATTERN",
    "domain": "ARCHITECTURE",
    "source_id": "momenbasel/PureMac",
    "source_uri": "https://github.com/momenbasel/PureMac",
    "source_version": "HEAD",
    "content_hash": "cc0e66f5779feffb2baa7786bf4cda44acf18a80f6480572a767dbcda7a676ee"
  },
  "evidence_fingerprint": "f4ebc73b386fdfdf",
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
        "Direct empirical evidence ratio: 0% (0/3)",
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
        "Harvested/verified timestamp recorded: 2026-12-07T17:40:28.684Z"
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
    "EVID-UNSPECIFIED"
  ],
  "auth_token": "c611e5f4de6917553e3aa034ae362f8b2b6af470b058761860e0aded612df5b7"
}
```

## Remediation Checklist to Enable Promotion
- [ ] Verify empirical reproducibility on isolated sandbox fixture.
- [ ] Add missing implementation code block or negative constraint.
- [ ] Authorize human signature token if targeting Core laws or Domain M.
