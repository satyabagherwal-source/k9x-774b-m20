# Candidate Directive: [CD-9YFY] keep the sound mixer from hanging the app when an audio device disappears

<!-- PROVENANCE_START
{
  "source_repository": "jacklandrin/OnlySwitch",
  "source_url": "https://github.com/jacklandrin/OnlySwitch",
  "source_version": "d05a8adc",
  "license": "MIT",
  "timestamp": "2026-12-25T07:59:56.830Z",
  "ai_provider": "zero-clone-structural-synthesizer",
  "generator_version": "2.0.0-universal",
  "learning_id": "learn-github-jacklandrin-onlyswitch",
  "canonical_classification": "candidate_directive"
}
PROVENANCE_END -->
> **Provenance**: Harvested from [jacklandrin/OnlySwitch](https://github.com/jacklandrin/OnlySwitch) (Revision: `d05a8adc`).  
> **License**: MIT | **Timestamp**: `2026-12-25T07:59:56.830Z`  
> **Learning ID**: `learn-github-jacklandrin-onlyswitch`


## Lifecycle Status
- **Current Status**: `STAGED_FOR_REVIEW`
- **Rejection / Holding Reason**: Quarantined for review: Incomplete rule definition or ungrounded evidence ()
- **Retry Eligibility**: `YES`
- **Candidate Domain**: Domain G

## Original Learning Payload (100% Preserved)
**RULE**:
When implementing operations in `ARCHITECTURE.md`, engineers MUST enforce rigorous boundary validation, safe state transitions, and memory/concurrency invariants as established by production defect remediation in jacklandrin/OnlySwitch. All inputs crossing module boundaries must be explicitly verified before state persistence.

**WHY**:
Prevents defects observed in production commit `92282dcc`: keep the sound mixer from hanging the app when an audio device disappears. Unvalidated execution paths cause runtime exceptions, race conditions, and silent state corruption under concurrent workloads.

**WHEN TO APPLY**:
Subsystems managing Swift data structures, boundary deserialization, API parsing, or resource lifecycles matching `ARCHITECTURE.md`.

**VERIFIED IMPLEMENTATION PATTERN**:
```swift
// Verified production-grade fix pattern:
Device-list/default-device and physical format/rate/alive listeners continue while panels are closed. Snapshots include actual output stream formats and buffer channel layouts; identical HAL notifications, including private aggregate creation/removal, do not trigger reconstruction or retry loops. Configurations reconcile only against live endpoints, and source ownership is revalidated before reconnecting stale process handles. Source exit and Mixer disable release chains; persisted routing intent is restored by the feature when a source/device returns. Core Audio clock synchronization, transport latency, and perceived alignment across physical devices require live hardware verification beyond deterministic renderer tests. Every property listener goes through `AudioPropertyListener`, which never uses the main queue: CoreAudio waits for the listeners of a disappearing device while holding a lock that AVFoundation needs on the main thread, so a main-queue listener can hang the app.
```

**NEGATIVE CONSTRAINT**:
```swift
// Induced defect failure mode:
Device-list/default-device and physical format/rate/alive listeners continue while panels are closed. Snapshots include actual output stream formats and buffer channel layouts; identical HAL notifications, including private aggregate creation/removal, do not trigger reconstruction or retry loops. Configurations reconcile only against live endpoints, and source ownership is revalidated before reconnecting stale process handles. Source exit and Mixer disable release chains; persisted routing intent is restored by the feature when a source/device returns. Core Audio clock synchronization, transport latency, and perceived alignment across physical devices require live hardware verification beyond deterministic renderer tests.
```

**VERIFICATION METHOD**:
Automated regression test asserting that input states reproducing defect `92282dcc` are properly handled with clean fallback behavior.

## Quality Gate Validation Dimensions
```json
{
  "validator_version": "0.1.0",
  "validated_at": "2026-12-25T07:59:56.828Z",
  "decision": "NEEDS_REVIEW",
  "decision_reason": "Quarantined for review: Incomplete rule definition or ungrounded evidence ()",
  "recommended_action": "QUARANTINE_FOR_REVIEW",
  "confidence_score": 0.69,
  "confidence_justification": "Evaluated across 7 dimensions (Score: 69%). Source=PASS (TIER_3_COMMUNITY_OPEN), Evidence=FAIL (0 effective sources), Correctness=PASS, Reusability=PASS, Completeness=PASS, Freshness=WARN, Conflict=PASS.",
  "item": {
    "id": "cand-1798185596828",
    "title": "keep the sound mixer from hanging the app when an audio device disappears",
    "category": "ENGINEERING_PATTERN",
    "domain": "ARCHITECTURE",
    "source_id": "jacklandrin/OnlySwitch",
    "source_uri": "https://github.com/jacklandrin/OnlySwitch",
    "source_version": "HEAD",
    "content_hash": "154444776eb781eb08433bd3badea98b1de47580b0e026023dcda1e3da99ee74"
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
        "Harvested/verified timestamp recorded: 2026-12-25T07:59:56.828Z"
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
  "auth_token": "ffd054e457e37c332fdba2b09368b96f294144ad346ebc49a0684185afefd679"
}
```

## Remediation Checklist to Enable Promotion
- [ ] Verify empirical reproducibility on isolated sandbox fixture.
- [ ] Add missing implementation code block or negative constraint.
- [ ] Authorize human signature token if targeting Core laws or Domain M.
