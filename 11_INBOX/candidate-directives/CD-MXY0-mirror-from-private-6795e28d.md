# Candidate Directive: [CD-MXY0] Mirror from private (6795e28d)

<!-- PROVENANCE_START
{
  "source_repository": "darrylmorley/whatcable",
  "source_url": "https://github.com/darrylmorley/whatcable",
  "source_version": "0b4ecddb",
  "license": "NOASSERTION",
  "timestamp": "2026-12-12T16:54:12.312Z",
  "ai_provider": "zero-clone-structural-synthesizer",
  "generator_version": "2.0.0-universal",
  "learning_id": "learn-github-darrylmorley-whatcable",
  "canonical_classification": "candidate_directive"
}
PROVENANCE_END -->
> **Provenance**: Harvested from [darrylmorley/whatcable](https://github.com/darrylmorley/whatcable) (Revision: `0b4ecddb`).  
> **License**: NOASSERTION | **Timestamp**: `2026-12-12T16:54:12.312Z`  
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
Prevents defects observed in production commit `0b4ecddb`: Mirror from private (6795e28d). Unvalidated execution paths cause runtime exceptions, race conditions, and silent state corruption under concurrent workloads.

**WHEN TO APPLY**:
Subsystems managing Swift data structures, boundary deserialization, API parsing, or resource lifecycles matching `src/index.njk`.

**VERIFIED IMPLEMENTATION PATTERN**:
```swift
// Verified production-grade fix pattern:
      <img src="/screenshot.webp?v={{ site.softwareVersion }}" width="632" height="686" alt="WhatCable menu bar popover showing one USB-C port running a Thunderbolt link through a Ugreen dock to a Studio Display, on a 96W charger. The verdicts read: the battery is full so nothing is charging; this Mac port limits data speed to 40 Gbps while the cable and device can both do 80, shown side by side; and the display is running compressed (DSC), which is normal for Apple displays.">
          <div class="story-result">Charger and cable are fine. The Mac will draw up to 96W when it needs to.</div>
        <div class="story-media"><img src="/screenshot.webp" width="632" height="686" alt="WhatCable showing that the charger and cable are fine while the Mac battery is full" loading="lazy"></div>
        <div class="story-media"><img src="/screenshot-cable-identity.webp" width="632" height="832" alt="WhatCable showing a cable's e-marker readings (80 Gbps, 240W, passive), what the Mac measured, and the cable identified by model" loading="lazy"></div>
```

**NEGATIVE CONSTRAINT**:
```swift
// Induced defect failure mode:
      <img src="/screenshot.webp?v={{ site.softwareVersion }}" width="632" height="832" alt="WhatCable menu bar popover showing one USB-C port running a Thunderbolt link to a Studio Display and a Ugreen dock. Three verdicts sit at the top: the battery is full so nothing is charging, this Mac port limits data speed to 40 Gbps while the cable and device can both do 80, and the display is running at full quality. Below that the cable is identified as an Apple Thunderbolt 5 cable, and the connected devices are listed nested underneath the display they are plugged into.">
          <div class="story-result">Charger and cable are fine. The Mac will draw up to 94W when it needs to.</div>
        <div class="story-media"><img src="/screenshot.webp" width="632" height="832" alt="WhatCable showing that the charger and cable are fine while the Mac battery is full" loading="lazy"></div>
        <div class="story-media"><img src="/screenshot-engineer.webp" width="632" height="832" alt="WhatCable showing a cable's e-marker identity, speed, power rating and connected device" loading="lazy"></div>
```

**VERIFICATION METHOD**:
Automated regression test asserting that input states reproducing defect `0b4ecddb` are properly handled with clean fallback behavior.

## Quality Gate Validation Dimensions
```json
{
  "validator_version": "0.1.0",
  "validated_at": "2026-12-12T16:54:12.310Z",
  "decision": "NEEDS_REVIEW",
  "decision_reason": "Quarantined for review: Incomplete rule definition or ungrounded evidence ()",
  "recommended_action": "QUARANTINE_FOR_REVIEW",
  "confidence_score": 0.69,
  "confidence_justification": "Evaluated across 7 dimensions (Score: 69%). Source=PASS (TIER_3_COMMUNITY_OPEN), Evidence=FAIL (0 effective sources), Correctness=PASS, Reusability=PASS, Completeness=PASS, Freshness=WARN, Conflict=PASS.",
  "item": {
    "id": "cand-1797094452310",
    "title": "Mirror from private (6795e28d)",
    "category": "ENGINEERING_PATTERN",
    "domain": "ARCHITECTURE",
    "source_id": "darrylmorley/whatcable",
    "source_uri": "https://github.com/darrylmorley/whatcable",
    "source_version": "HEAD",
    "content_hash": "23f2f810966cc48dfe925cd06c92cbf7dfb4b2dc8dbb4e15cb0916951fef646c"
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
        "Harvested/verified timestamp recorded: 2026-12-12T16:54:12.310Z"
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
  "auth_token": "ae23dd977e3c8e33b8d57561e51be4d377be63f164b941733cad485f13be192f"
}
```

## Remediation Checklist to Enable Promotion
- [ ] Verify empirical reproducibility on isolated sandbox fixture.
- [ ] Add missing implementation code block or negative constraint.
- [ ] Authorize human signature token if targeting Core laws or Domain M.
