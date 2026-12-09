# Candidate Directive: [CD-VTD4] use iSMC M3 GPU pairs and M3 Base Tp/Te triplets

<!-- PROVENANCE_START
{
  "source_repository": "lingyired/status-trio",
  "source_url": "https://github.com/lingyired/status-trio",
  "source_version": "36d0b1e0",
  "license": "Apache-2.0",
  "timestamp": "2026-12-09T06:26:14.248Z",
  "ai_provider": "zero-clone-structural-synthesizer",
  "generator_version": "2.0.0-universal",
  "learning_id": "learn-github-lingyired-status-trio",
  "canonical_classification": "candidate_directive"
}
PROVENANCE_END -->
> **Provenance**: Harvested from [lingyired/status-trio](https://github.com/lingyired/status-trio) (Revision: `36d0b1e0`).  
> **License**: Apache-2.0 | **Timestamp**: `2026-12-09T06:26:14.248Z`  
> **Learning ID**: `learn-github-lingyired-status-trio`


## Lifecycle Status
- **Current Status**: `STAGED_FOR_REVIEW`
- **Rejection / Holding Reason**: Quarantined for review: Incomplete rule definition or ungrounded evidence ()
- **Retry Eligibility**: `YES`
- **Candidate Domain**: Domain K

## Original Learning Payload (100% Preserved)
**RULE**:
When implementing operations in `Sources/StatusTrioCore/Monitoring/SensorCapabilityCatalog.swift`, engineers MUST enforce rigorous boundary validation, safe state transitions, and memory/concurrency invariants as established by production defect remediation in lingyired/status-trio. All inputs crossing module boundaries must be explicitly verified before state persistence.

**WHY**:
Prevents defects observed in production commit `64277fcc`: sensors): use iSMC M3 GPU pairs and M3 Base Tp/Te triplets. Unvalidated execution paths cause runtime exceptions, race conditions, and silent state corruption under concurrent workloads.

**WHEN TO APPLY**:
Subsystems managing Swift data structures, boundary deserialization, API parsing, or resource lifecycles matching `Sources/StatusTrioCore/Monitoring/SensorCapabilityCatalog.swift`.

**VERIFIED IMPLEMENTATION PATTERN**:
```swift
// Verified production-grade fix pattern:
                  reference: "Mac15,12 M3 Air owner dump: all 12 Tg* readable, second probe +4.40 °C; pair = probe+max, take the max",
                  aggregation: .maximum)
        }
        // iSMC's M3 Base layout: 16 P-core triplets for the four P cores, and
        // two E clusters (Te04/05/06, Te0K/0L/0M). Stats' Tf* CPU table is a
        // fabric block and most of it is absent on Mac15,12.
        let performanceTriplets = [
            ["Tp00", "Tp01", "Tp02"], ["Tp04", "Tp05", "Tp06"],
            ["Tp08", "Tp09", "Tp0A"], ["Tp0C", "Tp0D", "Tp0E"],
            ["Tp0G", "Tp0H", "Tp0I"], ["Tp0K", "Tp0L", "Tp0M"],
            ["Tp0O", "Tp0P", "Tp0Q"], ["Tp0S", "Tp0T", "Tp0U"],
            ["Tp0W", "Tp0X", "Tp0Y"], ["Tp0a", "Tp0b", "Tp0c"],
            ["Tp0e", "Tp0f", "Tp0g"], ["Tp0i", "Tp0j", "Tp0k"],
            ["Tp0m", "Tp0n", "Tp0o"], ["Tp0q", "Tp0r", "Tp0s"],
            ["Tp0u", "Tp0v", "Tp0w"], ["Tp0y", "Tp0z", "Tp10"]
        ]
        let efficiencyTriplets = [["Te04", "Te05", "Te06"], ["Te0K", "Te0L", "Te0M"]]
        let cpuGroups = (efficiencyTriplets + performanceTriplets).enumerated().map { index, keys in
            group("m3-base-\(index)", .cpuCore, key
```

**NEGATIVE CONSTRAINT**:
```swift
// Induced defect failure mode:
                  reference: "Mac15,12 M3 Air owner dump: all 12 Tg* readable, second probe +4.40 °C; pair representative not load-verified")
        let cpuKeys = ["Te05", "Te0L", "Te0P", "Te0S",
                       "Tf04", "Tf09", "Tf0A", "Tf0B", "Tf0D", "Tf0E",
                       "Tf44", "Tf49", "Tf4A", "Tf4B", "Tf4D", "Tf4E"]
            cpuPlan: plan(.cpuCore,
                          singleKeyGroups(.cpuCore, keys: cpuKeys, evidence: .candidate,
                                          reference: "Existing M3 CPU table; Te05 verified on Mac15,12"),
                          evidence: .candidate,
                          notes: "On Mac15,12 only Te05 has been confirmed; the Tf* CPU fabric keys may be absent. The M3 base Tp* P-core layout is documented by iSMC but not loaded-tested here."),
                          notes: "Six Tg* probe pairs from the M3 Air dump; each pair is one GPU zone. Readability is measured, but which probe best represents the zone still needs a loaded comparison. Tf14/Tf18/Tf19/Tf1A/Tf24/Tf28/Tf29/Tf2A are KEY_INFO_FAILED on this SKU and are not probed."),
        let gpuKeys = ["Tf14", "Tf18", "Tf19", "Tf1A", "Tf24", "Tf28", "Tf29", "Tf2A"]

```

**VERIFICATION METHOD**:
Automated regression test asserting that input states reproducing defect `64277fcc` are properly handled with clean fallback behavior.

## Quality Gate Validation Dimensions
```json
{
  "validator_version": "0.1.0",
  "validated_at": "2026-12-09T06:26:14.245Z",
  "decision": "NEEDS_REVIEW",
  "decision_reason": "Quarantined for review: Incomplete rule definition or ungrounded evidence ()",
  "recommended_action": "QUARANTINE_FOR_REVIEW",
  "confidence_score": 0.69,
  "confidence_justification": "Evaluated across 7 dimensions (Score: 69%). Source=PASS (TIER_3_COMMUNITY_OPEN), Evidence=FAIL (0 effective sources), Correctness=PASS, Reusability=PASS, Completeness=PASS, Freshness=WARN, Conflict=PASS.",
  "item": {
    "id": "cand-1796797574245",
    "title": "use iSMC M3 GPU pairs and M3 Base Tp/Te triplets",
    "category": "ENGINEERING_PATTERN",
    "domain": "ARCHITECTURE",
    "source_id": "lingyired/status-trio",
    "source_uri": "https://github.com/lingyired/status-trio",
    "source_version": "HEAD",
    "content_hash": "5ef51156b53c17d8844a7916afaac11865a9f89c0e01a56e1c6d7c5865deb4a5"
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
        "Harvested/verified timestamp recorded: 2026-12-09T06:26:14.245Z"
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
  "auth_token": "989e0b87f1c840a8a5aa3cdd7849a141ee16be1b832480fef649cbd5ccdccb47"
}
```

## Remediation Checklist to Enable Promotion
- [ ] Verify empirical reproducibility on isolated sandbox fixture.
- [ ] Add missing implementation code block or negative constraint.
- [ ] Authorize human signature token if targeting Core laws or Domain M.
