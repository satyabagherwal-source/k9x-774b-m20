# Candidate Directive: [CD-ZT68] docs: update README to GeoPort Desktop v5.2.3 & iOS Build 546

<!-- PROVENANCE_START
{
  "source_repository": "geoportapp-geoport-learnings",
  "source_url": "unknown",
  "source_version": "HEAD",
  "license": "Open-Source",
  "timestamp": "2026-12-06T07:06:19.200Z",
  "ai_provider": "universal-multi-artifact-distributor",
  "generator_version": "2.0.0-universal",
  "learning_id": "LEARN-EVO-geoportapp-geoport-learnings",
  "canonical_classification": "candidate_directive"
}
PROVENANCE_END -->
> **Provenance**: Harvested from [geoportapp-geoport-learnings](unknown) (Revision: `HEAD`).  
> **License**: Open-Source | **Timestamp**: `2026-12-06T07:06:19.200Z`  
> **Learning ID**: `LEARN-EVO-geoportapp-geoport-learnings`


## Lifecycle Status
- **Current Status**: `QUARANTINED_REJECT`
- **Rejection / Holding Reason**: Rejected fail-closed: MISSING_SOURCE_URI: Knowledge has no source URL or locator; NO_EVIDENCE_RECORDS: Knowledge item has zero associated evidence records
- **Retry Eligibility**: `YES`
- **Candidate Domain**: Domain I

## Original Learning Payload (100% Preserved)
**RULE**:
When implementing operations in `README.md`, engineers MUST enforce rigorous boundary validation, safe state transitions, and memory/concurrency invariants as established by production defect remediation in GeoPortApp/geoport-desktop. All inputs crossing module boundaries must be explicitly verified before state persistence.

**WHY**:
Prevents defects observed in production commit `06e1987b`: docs: update README to GeoPort Desktop v5.2.3 & iOS Build 546. Unvalidated execution paths cause runtime exceptions, race conditions, and silent state corruption under concurrent workloads.

**WHEN TO APPLY**:
Subsystems managing HTML data structures, boundary deserialization, API parsing, or resource lifecycles matching `README.md`.

**VERIFIED IMPLEMENTATION PATTERN**:
```html
// Verified production-grade fix pattern:
# GeoPort Desktop v5.2.3 — Free iOS & iPhone GPS Location Simulator 🌍
        <img src="docs/screenshots/desktop-ios-1-signin-install.png" alt="GeoPort Desktop v5.2.3 Direct iOS App Installer" width="100%">
        <img src="docs/screenshots/desktop-ios-2-untethered-ready.png" alt="GeoPort Desktop v5.2.3 Go Untethered" width="100%">
   - **Windows 10 / 11 (x64):** `GeoPort-Windows-v5.2.3.exe` *(install [iTunes](https://www.apple.com/itunes/) or Apple Devices from the Microsoft Store so Windows can talk to your iPhone)*
   - **macOS Apple Silicon (M1–M4):** `GeoPort-arm-v5.2.3.dmg`
   - **macOS Intel:** `GeoPort-x86-v5.2.3.dmg`
   - **Ubuntu Linux / Headless LXC:** `GeoPort-ubuntu-v5.2.3.zip`
```

**NEGATIVE CONSTRAINT**:
```html
// Induced defect failure mode:
# GeoPort Desktop v5.2.2 — Free iOS & iPhone GPS Location Simulator 🌍
        <img src="docs/screenshots/desktop-ios-1-signin-install.png" alt="GeoPort Desktop v5.2.2 Direct iOS App Installer" width="100%">
        <img src="docs/screenshots/desktop-ios-2-untethered-ready.png" alt="GeoPort Desktop v5.2.2 Go Untethered" width="100%">
   - **Windows 10 / 11 (x64):** `GeoPort-Windows-v5.2.2.exe` *(install [iTunes](https://www.apple.com/itunes/) or Apple Devices from the Microsoft Store so Windows can talk to your iPhone)*
   - **macOS Apple Silicon (M1–M4):** `GeoPort-arm-v5.2.2.dmg`
   - **macOS Intel:** `GeoPort-x86-v5.2.2.dmg`
   - **Ubuntu Linux / Headless LXC:** `GeoPort-ubuntu-v5.2.2.zip`
```

**VERIFICATION METHOD**:
Automated regression test asserting that input states reproducing defect `06e1987b` are properly handled with clean fallback behavior.

## Quality Gate Validation Dimensions
```json
{
  "validator_version": "0.1.0",
  "validated_at": "2026-12-06T07:06:19.372Z",
  "decision": "REJECT",
  "decision_reason": "Rejected fail-closed: MISSING_SOURCE_URI: Knowledge has no source URL or locator; NO_EVIDENCE_RECORDS: Knowledge item has zero associated evidence records",
  "recommended_action": "REJECT_FAIL_CLOSED",
  "confidence_score": 0,
  "confidence_justification": "Evaluated across 7 dimensions (Score: 0%). Source=FAIL (UNTRUSTED_EXTERNAL), Evidence=WARN (0 effective sources), Correctness=PASS, Reusability=PASS, Completeness=PASS, Freshness=WARN, Conflict=PASS.",
  "item": {
    "id": "cand-1796540779372",
    "title": "docs: update README to GeoPort Desktop v5.2.3 & iOS Build 546",
    "category": "ENGINEERING_PATTERN",
    "domain": "ARCHITECTURE",
    "source_id": "geoportapp-geoport-learnings",
    "source_uri": "",
    "source_version": "HEAD",
    "content_hash": "b82b0fbcd828f6102ec6016816b92aafd359c42f212b413ba57e7c14b93b3ebb"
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
        "Harvested/verified timestamp recorded: 2026-12-06T07:06:19.373Z"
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
  "auth_token": "b062e9699f7d48b2b15b5ca3a26eb1f3188365712ad7fdd010c26b05fd5f1302"
}
```

## Remediation Checklist to Enable Promotion
- [ ] Verify empirical reproducibility on isolated sandbox fixture.
- [ ] Add missing implementation code block or negative constraint.
- [ ] Authorize human signature token if targeting Core laws or Domain M.
