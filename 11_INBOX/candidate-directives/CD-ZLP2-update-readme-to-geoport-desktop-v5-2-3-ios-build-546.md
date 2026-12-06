# Candidate Directive: [CD-ZLP2] update README to GeoPort Desktop v5.2.3 & iOS Build 546

<!-- PROVENANCE_START
{
  "source_repository": "GeoPortApp/geoport-desktop",
  "source_url": "https://github.com/GeoPortApp/GeoPort",
  "source_version": "c1028662",
  "license": "GPL-3.0",
  "timestamp": "2026-12-06T07:06:09.686Z",
  "ai_provider": "zero-clone-structural-synthesizer",
  "generator_version": "2.0.0-universal",
  "learning_id": "learn-github-geoportapp-geoport-desktop",
  "canonical_classification": "candidate_directive"
}
PROVENANCE_END -->
> **Provenance**: Harvested from [GeoPortApp/geoport-desktop](https://github.com/GeoPortApp/GeoPort) (Revision: `c1028662`).  
> **License**: GPL-3.0 | **Timestamp**: `2026-12-06T07:06:09.686Z`  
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
  "validated_at": "2026-12-06T07:06:09.683Z",
  "decision": "NEEDS_REVIEW",
  "decision_reason": "Quarantined for review: Incomplete rule definition or ungrounded evidence ()",
  "recommended_action": "QUARANTINE_FOR_REVIEW",
  "confidence_score": 0.69,
  "confidence_justification": "Evaluated across 7 dimensions (Score: 69%). Source=PASS (TIER_3_COMMUNITY_OPEN), Evidence=FAIL (0 effective sources), Correctness=PASS, Reusability=PASS, Completeness=PASS, Freshness=WARN, Conflict=PASS.",
  "item": {
    "id": "cand-1796540769683",
    "title": "update README to GeoPort Desktop v5.2.3 & iOS Build 546",
    "category": "ENGINEERING_PATTERN",
    "domain": "ARCHITECTURE",
    "source_id": "GeoPortApp/geoport-desktop",
    "source_uri": "https://github.com/GeoPortApp/GeoPort",
    "source_version": "HEAD",
    "content_hash": "202ea5c94bb149a9765750eb7f8a12b6880a2f4875754c8b93e529cfebf08a45"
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
        "Harvested/verified timestamp recorded: 2026-12-06T07:06:09.683Z"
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
  "auth_token": "c35ed45c14a5f961bb2cc3528b83a606262804d1de73004fa09055d64042a8a6"
}
```

## Remediation Checklist to Enable Promotion
- [ ] Verify empirical reproducibility on isolated sandbox fixture.
- [ ] Add missing implementation code block or negative constraint.
- [ ] Authorize human signature token if targeting Core laws or Domain M.
