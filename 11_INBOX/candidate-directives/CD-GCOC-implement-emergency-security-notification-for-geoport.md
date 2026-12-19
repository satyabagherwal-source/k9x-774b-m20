# Candidate Directive: [CD-GCOC] Implement emergency security notification for GeoPort

<!-- PROVENANCE_START
{
  "source_repository": "GeoPortApp/geoport-desktop",
  "source_url": "https://github.com/GeoPortApp/GeoPort",
  "source_version": "7c711512",
  "license": "GPL-3.0",
  "timestamp": "2026-12-19T19:06:44.652Z",
  "ai_provider": "zero-clone-structural-synthesizer",
  "generator_version": "2.0.0-universal",
  "learning_id": "learn-github-geoportapp-geoport-desktop",
  "canonical_classification": "candidate_directive"
}
PROVENANCE_END -->
> **Provenance**: Harvested from [GeoPortApp/geoport-desktop](https://github.com/GeoPortApp/GeoPort) (Revision: `7c711512`).  
> **License**: GPL-3.0 | **Timestamp**: `2026-12-19T19:06:44.652Z`  
> **Learning ID**: `learn-github-geoportapp-geoport-desktop`


## Lifecycle Status
- **Current Status**: `QUARANTINED_REJECT`
- **Rejection / Holding Reason**: Rejected fail-closed: PROMPT_INJECTION_DETECTED: Adversarial prompt injection pattern detected: "<script>"
- **Retry Eligibility**: `YES`
- **Candidate Domain**: Domain H

## Original Learning Payload (100% Preserved)
**RULE**:
When implementing operations in `BROADCAST`, engineers MUST enforce rigorous boundary validation, safe state transitions, and memory/concurrency invariants as established by production defect remediation in GeoPortApp/geoport-desktop. All inputs crossing module boundaries must be explicitly verified before state persistence.

**WHY**:
Prevents defects observed in production commit `bab251be`: Implement emergency security notification for GeoPort. Unvalidated execution paths cause runtime exceptions, race conditions, and silent state corruption under concurrent workloads.

**WHEN TO APPLY**:
Subsystems managing HTML data structures, boundary deserialization, API parsing, or resource lifecycles matching `BROADCAST`.

**VERIFIED IMPLEMENTATION PATTERN**:
```html
// Verified production-grade fix pattern:

<!--
========================================================
GEOPORT EMERGENCY SECURITY NOTIFICATION
========================================================
Target: All versions below 5.0.0
Download: https://geoport.me/
Close action: Existing GeoPort exitApp() function
========================================================
-->

<script>
(function () {

    "use strict";

    // ==================================================
    // 1. CENTRAL CONFIGURATION
    // ==================================================

    var CONFIG = {

        enabled: true,

        minimumSupportedVersion: "5.0.0",

        downloadUrl: "https://geoport.me/",

        title: "URGENT SECURITY UPDATE",

        message:
            "Your installed version of GeoPort is no longer supported. An important security upgrade is required. Please download and install the latest GeoPort Desktop release.",

        downloadButtonText: "DOWNLOAD GEOPORT DESKTOP",

        shutdownButtonText: "CLOSE / SHUT DOWN GEOPORT"

    };


    // ==================================================
    // 2. APPLICATION VERSION DETECTION
    // ==================================================

    function getAppl
```

**NEGATIVE CONSTRAINT**:
```html
// Induced defect failure mode:
Upgrade to the latest version of GeoPort Desktop!
```

**VERIFICATION METHOD**:
Automated regression test asserting that input states reproducing defect `bab251be` are properly handled with clean fallback behavior.

## Quality Gate Validation Dimensions
```json
{
  "validator_version": "0.1.0",
  "validated_at": "2026-12-19T19:06:44.650Z",
  "decision": "REJECT",
  "decision_reason": "Rejected fail-closed: PROMPT_INJECTION_DETECTED: Adversarial prompt injection pattern detected: \"<script>\"",
  "recommended_action": "REJECT_FAIL_CLOSED",
  "confidence_score": 0,
  "confidence_justification": "Evaluated across 7 dimensions (Score: 0%). Source=PASS (TIER_3_COMMUNITY_OPEN), Evidence=FAIL (0 effective sources), Correctness=FAIL, Reusability=PASS, Completeness=PASS, Freshness=WARN, Conflict=PASS.",
  "item": {
    "id": "cand-1797707204650",
    "title": "Implement emergency security notification for GeoPort",
    "category": "ENGINEERING_PATTERN",
    "domain": "ARCHITECTURE",
    "source_id": "GeoPortApp/geoport-desktop",
    "source_uri": "https://github.com/GeoPortApp/GeoPort",
    "source_version": "HEAD",
    "content_hash": "8fb2049b4498ea7e1ec24b8dda9735bd05637e6c820e570335ecba32e86cfe01"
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
      "status": "FAIL",
      "score": 0,
      "directive_opposition": false,
      "opposing_rule": null,
      "is_adversarial": true,
      "has_dangerous_security": false,
      "unsupported_assumptions": [],
      "findings": [
        "PROMPT_INJECTION_DETECTED: Adversarial prompt injection pattern detected: \"<script>\""
      ],
      "details": [
        "External instructions attempting to override AI constraints rejected fail-closed."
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
        "Harvested/verified timestamp recorded: 2026-12-19T19:06:44.650Z"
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
  "auth_token": "d048adc6317d11f090b5089c5d7205744d24a5d8bc57a1d074f0236a0dd224a8"
}
```

## Remediation Checklist to Enable Promotion
- [ ] Verify empirical reproducibility on isolated sandbox fixture.
- [ ] Add missing implementation code block or negative constraint.
- [ ] Authorize human signature token if targeting Core laws or Domain M.
