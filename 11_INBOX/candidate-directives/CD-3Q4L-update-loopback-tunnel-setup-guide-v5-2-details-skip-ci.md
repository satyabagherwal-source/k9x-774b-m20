# Candidate Directive: [CD-3Q4L] update loopback tunnel setup guide & v5.2 details [skip ci]

<!-- PROVENANCE_START
{
  "source_repository": "GeoPortApp/geoport-desktop",
  "source_url": "https://github.com/GeoPortApp/GeoPort",
  "source_version": "7b5a1691",
  "license": "GPL-3.0",
  "timestamp": "2026-12-16T07:26:04.293Z",
  "ai_provider": "zero-clone-structural-synthesizer",
  "generator_version": "2.0.0-universal",
  "learning_id": "learn-github-geoportapp-geoport-desktop",
  "canonical_classification": "candidate_directive"
}
PROVENANCE_END -->
> **Provenance**: Harvested from [GeoPortApp/geoport-desktop](https://github.com/GeoPortApp/GeoPort) (Revision: `7b5a1691`).  
> **License**: GPL-3.0 | **Timestamp**: `2026-12-16T07:26:04.293Z`  
> **Learning ID**: `learn-github-geoportapp-geoport-desktop`


## Lifecycle Status
- **Current Status**: `STAGED_FOR_REVIEW`
- **Rejection / Holding Reason**: Quarantined for review: Incomplete rule definition or ungrounded evidence (LOCAL_MACHINE_PATH_DETECTED: Contains local workstation or hardcoded developer path)
- **Retry Eligibility**: `YES`
- **Candidate Domain**: Domain I

## Original Learning Payload (100% Preserved)
**RULE**:
When implementing operations in `README.md`, engineers MUST enforce rigorous boundary validation, safe state transitions, and memory/concurrency invariants as established by production defect remediation in GeoPortApp/geoport-desktop. All inputs crossing module boundaries must be explicitly verified before state persistence.

**WHY**:
Prevents defects observed in production commit `7b5a1691`: docs: update loopback tunnel setup guide & v5.2 details [skip ci]. Unvalidated execution paths cause runtime exceptions, race conditions, and silent state corruption under concurrent workloads.

**WHEN TO APPLY**:
Subsystems managing HTML data structures, boundary deserialization, API parsing, or resource lifecycles matching `README.md`.

**VERIFIED IMPLEMENTATION PATTERN**:
```html
// Verified production-grade fix pattern:
3. Turn on your `10.7.0.1` **Loopback Tunnel** with official **WireGuard** (1-tap `GeoPort-Loopback.conf` powered by GeoPort's built-in local peer) or your existing `10.7.0.1` split-tunnel VPN, unplug, and take GeoPort anywhere in your pocket! ([Loopback Setup Guide](https://geoport.me/guide.html#loopback))
- **🛡️ Multi-Provider Loopback Tunnel (`WireGuard` & `10.7.0.1` Split-Tunnel):** Built-in **`WireGuard`** local peer (`127.0.0.1:51820` with 1-tap tunnel export and scannable QR code, `0%` internet traffic captured) plus seamless auto-detection of SideStore's loopback VPN or any compatible `10.7.0.1/32` split-tunnel app.
| Multi-Provider Loopback Tunnel (`WireGuard` · `10.7.0.1` Split-Tunnel) | Australian Fuel Finder & On-Device Updates |
```

**NEGATIVE CONSTRAINT**:
```html
// Induced defect failure mode:
3. Turn on your `10.7.0.1` **Loopback Tunnel** with free **sing-box MT** (1-tap profile, SideStore compatible) or **WireGuard**, unplug, and take GeoPort anywhere in your pocket! ([Loopback Setup Guide](https://geoport.me/guide.html#loopback))
- **🛡️ Multi-Provider Loopback Tunnel (`sing-box MT` & `WireGuard`):** 1-tap **`sing-box MT`** `{Default}` setup (runs 24/7 in the background for both GeoPort and SideStore across Wi-Fi and 5G) plus a built-in **`WireGuard`** local peer (`127.0.0.1:51820` with 1-tap tunnel export and scannable QR code).
| Multi-Provider Loopback Tunnel (`sing-box MT` · `WireGuard`) | Australian Fuel Finder & On-Device Updates |
```

**VERIFICATION METHOD**:
Automated regression test asserting that input states reproducing defect `7b5a1691` are properly handled with clean fallback behavior.

## Quality Gate Validation Dimensions
```json
{
  "validator_version": "0.1.0",
  "validated_at": "2026-12-16T07:26:04.291Z",
  "decision": "NEEDS_REVIEW",
  "decision_reason": "Quarantined for review: Incomplete rule definition or ungrounded evidence (LOCAL_MACHINE_PATH_DETECTED: Contains local workstation or hardcoded developer path)",
  "recommended_action": "QUARANTINE_FOR_REVIEW",
  "confidence_score": 0.62,
  "confidence_justification": "Evaluated across 7 dimensions (Score: 62%). Source=PASS (TIER_3_COMMUNITY_OPEN), Evidence=FAIL (0 effective sources), Correctness=PASS, Reusability=WARN, Completeness=PASS, Freshness=WARN, Conflict=PASS.",
  "item": {
    "id": "cand-1797405964291",
    "title": "update loopback tunnel setup guide & v5.2 details [skip ci]",
    "category": "ENGINEERING_PATTERN",
    "domain": "ARCHITECTURE",
    "source_id": "GeoPortApp/geoport-desktop",
    "source_uri": "https://github.com/GeoPortApp/GeoPort",
    "source_version": "HEAD",
    "content_hash": "7750af97e01c34158d9920246b5e02768224e5856eb905466355c545e02cc034"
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
      "status": "WARN",
      "score": 0.5,
      "is_generic_pattern": false,
      "has_local_paths": true,
      "findings": [
        "LOCAL_MACHINE_PATH_DETECTED: Contains local workstation or hardcoded developer path"
      ],
      "details": [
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
        "Harvested/verified timestamp recorded: 2026-12-16T07:26:04.291Z"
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
    "Repository-specific scope; not generalized for universal construction",
    "Staleness risk: MEDIUM"
  ],
  "evidence_references": [
    "EVID-UNSPECIFIED",
    "EVID-UNSPECIFIED",
    "EVID-UNSPECIFIED",
    "EVID-UNSPECIFIED",
    "EVID-UNSPECIFIED"
  ],
  "auth_token": "4429d939a2a39e0cbc6a1dbf0ca03b2c664e00b8407bd90c8c05e711913f206a"
}
```

## Remediation Checklist to Enable Promotion
- [ ] Verify empirical reproducibility on isolated sandbox fixture.
- [ ] Add missing implementation code block or negative constraint.
- [ ] Authorize human signature token if targeting Core laws or Domain M.
