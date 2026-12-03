# Candidate Directive: [CD-XJOU] docs(readme): update GeoPort for iOS to General Availability (GA), 20 languages

<!-- PROVENANCE_START
{
  "source_repository": "GeoPortApp/geoport-desktop",
  "source_url": "https://github.com/GeoPortApp/GeoPort",
  "source_version": "b555ae97",
  "license": "GPL-3.0",
  "timestamp": "2026-12-03T17:01:24.846Z",
  "ai_provider": "zero-clone-structural-synthesizer",
  "generator_version": "2.0.0-universal",
  "learning_id": "learn-github-geoportapp-geoport-desktop",
  "canonical_classification": "candidate_directive"
}
PROVENANCE_END -->
> **Provenance**: Harvested from [GeoPortApp/geoport-desktop](https://github.com/GeoPortApp/GeoPort) (Revision: `b555ae97`).  
> **License**: GPL-3.0 | **Timestamp**: `2026-12-03T17:01:24.846Z`  
> **Learning ID**: `learn-github-geoportapp-geoport-desktop`


## Lifecycle Status
- **Current Status**: `STAGED_FOR_REVIEW`
- **Rejection / Holding Reason**: Quarantined for review: Incomplete rule definition or ungrounded evidence ()
- **Retry Eligibility**: `YES`
- **Candidate Domain**: Domain I

## Original Learning Payload (100% Preserved)
**RULE**:
When implementing operations in `README.md`, engineers MUST enforce rigorous boundary validation, safe state transitions, and memory/concurrency invariants as established by production defect remediation in GeoPortApp/geoport-desktop. All inputs crossing module boundaries must be explicitly verified before state persistence.

**WHY**:
Prevents defects observed in production commit `b555ae97`: docs(readme): update GeoPort for iOS to General Availability (GA), 20 languages & GPX guides. Unvalidated execution paths cause runtime exceptions, race conditions, and silent state corruption under concurrent workloads.

**WHEN TO APPLY**:
Subsystems managing HTML data structures, boundary deserialization, API parsing, or resource lifecycles matching `README.md`.

**VERIFIED IMPLEMENTATION PATTERN**:
```html
// Verified production-grade fix pattern:
# GeoPort v5: Free iOS & iPhone GPS Location Simulator 🌍
> 🚀 **NOW LIVE IN GENERAL AVAILABILITY (GA):** Run GeoPort **100% untethered directly on your iPhone & iPad** after a one-time SideStore setup! Download at [**geoport.me/ios.html**](https://geoport.me/ios.html?utm_source=github&utm_medium=readme&utm_campaign=desktop_repo) and star our companion iOS repository ⭐ [**`GeoPortApp/geoport-ios`**](https://github.com/GeoPortApp/geoport-ios)!
  <a href="https://geoport.me"><strong>geoport.me</strong></a> &nbsp;&bull;&nbsp;
  <a href="https://geoport.me/ios.html?utm_source=github&utm_medium=readme&utm_campaign=desktop_repo#download"><strong>GeoPort for iOS (GA)</strong></a> &nbsp;&bull;&nbsp;
  <a href="https://github.com/GeoPortApp/geoport-ios"><strong>Star geoport-ios ⭐</strong></a> &nbsp;&bull;&nbsp;
  <a href="https://geoport.me/guide.html"><strong>4-Step Setup Guide</strong></a> &nbsp;&bull;&nbsp;
  <a href="https://geoport.me/gpx-route-simulator.html"><strong>GPX Route Guide</strong></a>
  <a href="https://geoport.me/ios.html?utm_source=github&utm_medium=readme&utm_campaign=desktop_repo#download">
    <img src="https://img.shields.io/badge/GeoPort%20iOS%20v5.1-Download%20Now%2
```

**NEGATIVE CONSTRAINT**:
```html
// Induced defect failure mode:
# GeoPort v5: Your iOS Location, Anywhere! 🌍

> **Want 100% untethered location simulation directly on your iPhone or iPad (no Mac/PC required)?** Explore [**GeoPort for iOS (`GeoPortApp/geoport-ios`)**](https://github.com/GeoPortApp/geoport-ios) and [**geoport.me/ios.html**](https://geoport.me/ios.html).
  <a href="https://geoport.me"><strong>https://geoport.me</strong></a> &nbsp;&bull;&nbsp;
  <a href="https://geoport.me/ios.html#waitlist"><strong>Untethered iOS Waitlist</strong></a> &nbsp;&bull;&nbsp;
  <a href="https://geoport.me/guide.html"><strong>Instruction Guide</strong></a>
  <a href="https://geoport.me/ios.html#waitlist">
    <img src="https://img.shields.io/badge/iOS%20Untethered-Register%20Waitlist-14b8a6?style=for-the-badge" alt="Register for the iOS Waitlist">
    <img src="https://img.shields.io/badge/Docs-Instruction%20Guide-38bdf8?style=for-the-badge" alt="Instruction Guide">

## Quality Gate Validation Dimensions
```json
{
  "validator_version": "0.1.0",
  "validated_at": "2026-12-03T17:01:24.839Z",
  "decision": "NEEDS_REVIEW",
  "decision_reason": "Quarantined for review: Incomplete rule definition or ungrounded evidence ()",
  "recommended_action": "QUARANTINE_FOR_REVIEW",
  "confidence_score": 0.69,
  "confidence_justification": "Evaluated across 7 dimensions (Score: 69%). Source=PASS (TIER_3_COMMUNITY_OPEN), Evidence=FAIL (0 effective sources), Correctness=PASS, Reusability=PASS, Completeness=PASS, Freshness=WARN, Conflict=PASS.",
  "item": {
    "id": "cand-1796317284839",
    "title": "docs(readme): update GeoPort for iOS to General Availability (GA), 20 languages",
    "category": "ENGINEERING_PATTERN",
    "domain": "ARCHITECTURE",
    "source_id": "GeoPortApp/geoport-desktop",
    "source_uri": "https://github.com/GeoPortApp/GeoPort",
    "source_version": "HEAD",
    "content_hash": "1a70efc597697495270f65df7eecda0bd699058f53d821c4d689c49889092f08"
  },
  "evidence_fingerprint": "94110ab92c61e587",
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
        "Direct empirical evidence ratio: 0% (0/2)",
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
        "Harvested/verified timestamp recorded: 2026-12-03T17:01:24.840Z"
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
    "EVID-UNSPECIFIED"
  ],
  "auth_token": "50fd40657071aa506b7fcb95bf214368082779894818eb1f838ed6e2404038f5"
}
```

## Remediation Checklist to Enable Promotion
- [ ] Verify empirical reproducibility on isolated sandbox fixture.
- [ ] Add missing implementation code block or negative constraint.
- [ ] Authorize human signature token if targeting Core laws or Domain M.
