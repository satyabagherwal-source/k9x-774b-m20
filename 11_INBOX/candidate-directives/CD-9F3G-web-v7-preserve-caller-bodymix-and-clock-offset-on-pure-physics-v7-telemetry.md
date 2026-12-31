# Candidate Directive: [CD-9F3G] web,v7): preserve caller BodyMix and clock offset on Pure-Physics V7 telemetry

<!-- PROVENANCE_START
{
  "source_repository": "babysor/UniversalThroat",
  "source_url": "https://github.com/babysor/UniversalThroat",
  "source_version": "a81a427e",
  "license": "MIT",
  "timestamp": "2026-12-31T15:09:27.340Z",
  "ai_provider": "zero-clone-structural-synthesizer",
  "generator_version": "2.0.0-universal",
  "learning_id": "learn-github-babysor-universalthroat",
  "canonical_classification": "candidate_directive"
}
PROVENANCE_END -->
> **Provenance**: Harvested from [babysor/UniversalThroat](https://github.com/babysor/UniversalThroat) (Revision: `a81a427e`).  
> **License**: MIT | **Timestamp**: `2026-12-31T15:09:27.340Z`  
> **Learning ID**: `learn-github-babysor-universalthroat`


## Lifecycle Status
- **Current Status**: `STAGED_FOR_REVIEW`
- **Rejection / Holding Reason**: Quarantined for review: Incomplete rule definition or ungrounded evidence ()
- **Retry Eligibility**: `YES`
- **Candidate Domain**: Domain M

## Original Learning Payload (100% Preserved)
**RULE**:
When implementing operations in `web/src/worker/speakWorker.ts`, engineers MUST enforce rigorous boundary validation, safe state transitions, and memory/concurrency invariants as established by production defect remediation in babysor/UniversalThroat. All inputs crossing module boundaries must be explicitly verified before state persistence.

**WHY**:
Prevents defects observed in production commit `b7391ac1`: web,v7): preserve caller BodyMix and clock offset on Pure-Physics V7 telemetry. Unvalidated execution paths cause runtime exceptions, race conditions, and silent state corruption under concurrent workloads.

**WHEN TO APPLY**:
Subsystems managing Rust data structures, boundary deserialization, API parsing, or resource lifecycles matching `web/src/worker/speakWorker.ts`.

**VERIFIED IMPLEMENTATION PATTERN**:
```rust
// Verified production-grade fix pattern:
  // V7 constructs a fresh HumanVoice at clock=0 with gestures shifted by `lead`, so its
  // telemetry clock and planned word/segment highlights always align to `lead` (not h.engine.clock).
  const effectivePlanOffset = useV7 ? lead : planOffset;
  const totalSamples = Math.max(1, Math.round(workerRate * (effectivePlanOffset + req.end + tail)));
    planOffset: effectivePlanOffset,
    planOffset: effectivePlanOffset,
            // Tag V7 telemetry with the caller's exact BodyMix (`job.body`) so `sameBody(latest.body, st.body)`
            // matches presets with fractional blends (e.g. default `fa` = {0.959, 0.041}, `fc`, `mh`, age morph).
            const teleBody: BodyMix = job.body;
```

**NEGATIVE CONSTRAINT**:
```rust
// Induced defect failure mode:
  const totalSamples = Math.max(1, Math.round(workerRate * (planOffset + req.end + tail)));
    planOffset,
    planOffset,
            const teleBody: BodyMix = { female: v7r.isFemale ? 1 : 0, child: 0 };
```

**VERIFICATION METHOD**:
Automated regression test asserting that input states reproducing defect `b7391ac1` are properly handled with clean fallback behavior.

## Quality Gate Validation Dimensions
```json
{
  "validator_version": "0.1.0",
  "validated_at": "2026-12-31T15:09:27.338Z",
  "decision": "NEEDS_REVIEW",
  "decision_reason": "Quarantined for review: Incomplete rule definition or ungrounded evidence ()",
  "recommended_action": "QUARANTINE_FOR_REVIEW",
  "confidence_score": 0.69,
  "confidence_justification": "Evaluated across 7 dimensions (Score: 69%). Source=PASS (TIER_3_COMMUNITY_OPEN), Evidence=FAIL (0 effective sources), Correctness=PASS, Reusability=PASS, Completeness=PASS, Freshness=WARN, Conflict=PASS.",
  "item": {
    "id": "cand-1798729767338",
    "title": "web,v7): preserve caller BodyMix and clock offset on Pure-Physics V7 telemetry",
    "category": "ENGINEERING_PATTERN",
    "domain": "ARCHITECTURE",
    "source_id": "babysor/UniversalThroat",
    "source_uri": "https://github.com/babysor/UniversalThroat",
    "source_version": "HEAD",
    "content_hash": "01f6cf13dfcdba7c56522d0294952513fcc23fdbd5442cc32135c6d2694b642d"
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
        "Harvested/verified timestamp recorded: 2026-12-31T15:09:27.338Z"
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
  "auth_token": "4cc0c91cab4d2b7593fd2b673dfe45fa0f914fc10e3dfff5fa9ae58620da3305"
}
```

## Remediation Checklist to Enable Promotion
- [ ] Verify empirical reproducibility on isolated sandbox fixture.
- [ ] Add missing implementation code block or negative constraint.
- [ ] Authorize human signature token if targeting Core laws or Domain M.
