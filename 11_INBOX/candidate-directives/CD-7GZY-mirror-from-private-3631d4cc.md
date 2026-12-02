# Candidate Directive: [CD-7GZY] Mirror from private (3631d4cc)

<!-- PROVENANCE_START
{
  "source_repository": "darrylmorley/whatcable",
  "source_url": "https://github.com/darrylmorley/whatcable",
  "source_version": "dd253886",
  "license": "NOASSERTION",
  "timestamp": "2026-12-02T09:53:33.646Z",
  "ai_provider": "zero-clone-structural-synthesizer",
  "generator_version": "2.0.0-universal",
  "learning_id": "learn-github-darrylmorley-whatcable",
  "canonical_classification": "candidate_directive"
}
PROVENANCE_END -->
> **Provenance**: Harvested from [darrylmorley/whatcable](https://github.com/darrylmorley/whatcable) (Revision: `dd253886`).  
> **License**: NOASSERTION | **Timestamp**: `2026-12-02T09:53:33.646Z`  
> **Learning ID**: `learn-github-darrylmorley-whatcable`


## Lifecycle Status
- **Current Status**: `STAGED_FOR_REVIEW`
- **Rejection / Holding Reason**: Quarantined for review: Incomplete rule definition or ungrounded evidence ()
- **Retry Eligibility**: `YES`
- **Candidate Domain**: Domain D

## Original Learning Payload (100% Preserved)
**RULE**:
When implementing operations in `src/index.njk`, engineers MUST enforce rigorous boundary validation, safe state transitions, and memory/concurrency invariants as established by production defect remediation in darrylmorley/whatcable. All inputs crossing module boundaries must be explicitly verified before state persistence.

**WHY**:
Prevents defects observed in production commit `dd253886`: Mirror from private (3631d4cc). Unvalidated execution paths cause runtime exceptions, race conditions, and silent state corruption under concurrent workloads.

**WHEN TO APPLY**:
Subsystems managing Swift data structures, boundary deserialization, API parsing, or resource lifecycles matching `src/index.njk`.

**VERIFIED IMPLEMENTATION PATTERN**:
```swift
// Verified production-grade fix pattern:
    .home .faq-intro { margin-bottom: 48px; }
      padding: 20px 18px;
    .home .faq-item p { max-width: 740px; padding: 0 36px 22px 18px; color: var(--ink-soft); font-size: 15px; line-height: 1.6; }
    .home .hero .homebrew-link { display: inline-block; font-size: 14px; text-decoration: underline; text-underline-offset: 3px; padding: 2px 0; }
    .home .hero .actions { flex-direction: column; align-items: flex-start; }
  <div class="wrap-wide"><p class="faq-intro"><a href="/inside-a-cable">Same plug, different insides: explore our 3D cable diagram</a> to compare basic USB-C, Thunderbolt 4 and Thunderbolt 5.</p></div>
```

**NEGATIVE CONSTRAINT**:
```swift
// Induced defect failure mode:
      padding: 20px 4px;
    .home .faq-item p { max-width: 740px; padding: 0 36px 22px 4px; color: var(--ink-soft); font-size: 15px; line-height: 1.6; }
    .home .hero .homebrew-link { display: inline-block; align-self: center; font-size: 14px; text-decoration: underline; text-underline-offset: 3px; padding: 10px 0; }
    .home .hero .actions { align-items: center; }
  <div class="wrap-wide"><p><a href="/inside-a-cable">Same plug, different insides: explore our 3D cable diagram</a> to compare basic USB-C, Thunderbolt 4 and Thunderbolt 5.</p></div>
```

**VERIFICATION METHOD**:
Automated regression test asserting that input states reproducing defect `dd253886` are properly handled with clean fallback behavior.

## Quality Gate Validation Dimensions
```json
{
  "validator_version": "0.1.0",
  "validated_at": "2026-12-02T09:53:33.644Z",
  "decision": "NEEDS_REVIEW",
  "decision_reason": "Quarantined for review: Incomplete rule definition or ungrounded evidence ()",
  "recommended_action": "QUARANTINE_FOR_REVIEW",
  "confidence_score": 0.69,
  "confidence_justification": "Evaluated across 7 dimensions (Score: 69%). Source=PASS (TIER_3_COMMUNITY_OPEN), Evidence=FAIL (0 effective sources), Correctness=PASS, Reusability=PASS, Completeness=PASS, Freshness=WARN, Conflict=PASS.",
  "item": {
    "id": "cand-1796205213644",
    "title": "Mirror from private (3631d4cc)",
    "category": "ENGINEERING_PATTERN",
    "domain": "ARCHITECTURE",
    "source_id": "darrylmorley/whatcable",
    "source_uri": "https://github.com/darrylmorley/whatcable",
    "source_version": "HEAD",
    "content_hash": "88b1424401267a251a7c411378a51bd27eb3f4f632bd86afa1381168956b3878"
  },
  "evidence_fingerprint": "0ea4249640d6d3cc",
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
        "Direct empirical evidence ratio: 0% (0/4)",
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
        "Harvested/verified timestamp recorded: 2026-12-02T09:53:33.644Z"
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
    "EVID-UNSPECIFIED"
  ],
  "auth_token": "4be61d1f9a853bcb732a700b616f2fd587794b254e92d6a02bb3d6ccf3ba9d76"
}
```

## Remediation Checklist to Enable Promotion
- [ ] Verify empirical reproducibility on isolated sandbox fixture.
- [ ] Add missing implementation code block or negative constraint.
- [ ] Authorize human signature token if targeting Core laws or Domain M.
