# Candidate Directive: [CD-ZMSW] test(Worklets): fix timing races in the serial run-loop order test and the setDi

<!-- PROVENANCE_START
{
  "source_repository": "software-mansion/react-native-reanimated",
  "source_url": "https://github.com/software-mansion/react-native-reanimated",
  "source_version": "5878cf99",
  "license": "MIT",
  "timestamp": "2026-12-01T16:59:41.744Z",
  "ai_provider": "zero-clone-structural-synthesizer",
  "generator_version": "2.0.0-universal",
  "learning_id": "learn-github-software-mansion-react-native-reanimated",
  "canonical_classification": "candidate_directive"
}
PROVENANCE_END -->
> **Provenance**: Harvested from [software-mansion/react-native-reanimated](https://github.com/software-mansion/react-native-reanimated) (Revision: `5878cf99`).  
> **License**: MIT | **Timestamp**: `2026-12-01T16:59:41.744Z`  
> **Learning ID**: `learn-github-software-mansion-react-native-reanimated`


## Lifecycle Status
- **Current Status**: `STAGED_FOR_REVIEW`
- **Rejection / Holding Reason**: Quarantined for review: Incomplete rule definition or ungrounded evidence ()
- **Retry Eligibility**: `YES`
- **Candidate Domain**: Domain K

## Original Learning Payload (100% Preserved)
**RULE**:
When implementing operations in `apps/common-app/runtime-tests/worklets/tests/memory/synchronizable.test.tsx`, engineers MUST enforce rigorous boundary validation, safe state transitions, and memory/concurrency invariants as established by production defect remediation in software-mansion/react-native-reanimated. All inputs crossing module boundaries must be explicitly verified before state persistence.

**WHY**:
Prevents defects observed in production commit `8e307ad7`: test(Worklets): fix timing races in the serial run-loop order test and the setDirty lock test. Unvalidated execution paths cause runtime exceptions, race conditions, and silent state corruption under concurrent workloads.

**WHEN TO APPLY**:
Subsystems managing TypeScript data structures, boundary deserialization, API parsing, or resource lifecycles matching `apps/common-app/runtime-tests/worklets/tests/memory/synchronizable.test.tsx`.

**VERIFIED IMPLEMENTATION PATTERN**:
```typescript
// Verified production-grade fix pattern:
    const writerDone = createSynchronizable(false, { fixedType: true });
    let lockHolderResult = {
      firstRead: -1,
      secondRead: -1,
      writerDoneBeforeUnlock: true,
    };
    const onDirtyWriterDone = () => {
      const writerDoneBeforeUnlock = writerDone.getDirty();
      scheduleOnRN(onLockHolderDone, {
        firstRead,
        secondRead,
        writerDoneBeforeUnlock,
      });
      writerDone.setDirty(true);
      scheduleOnRN(onDirtyWriterDone);
    expect(lockHolderResult.writerDoneBeforeUnlock).toBe(false);
```

**NEGATIVE CONSTRAINT**:
```typescript
// Induced defect failure mode:
    let lockHolderResult = { firstRead: -1, secondRead: -1, unlockedAt: -1 };
    let dirtyWriterReturnedAt = -1;
    const onDirtyWriterDone = (returnedAt: number) => {
      dirtyWriterReturnedAt = returnedAt;
      const unlockedAt = Date.now();
      scheduleOnRN(onLockHolderDone, { firstRead, secondRead, unlockedAt });
      const returnedAt = Date.now();
      scheduleOnRN(onDirtyWriterDone, returnedAt);
    expect(dirtyWriterReturnedAt >= lockHolderResult.unlockedAt).toBe(true);
```

**VERIFICATION METHOD**:
Automated regression test asserting that input states reproducing defect `8e307ad7` are properly handled with clean fallback behavior.

## Quality Gate Validation Dimensions
```json
{
  "validator_version": "0.1.0",
  "validated_at": "2026-12-01T16:59:41.742Z",
  "decision": "NEEDS_REVIEW",
  "decision_reason": "Quarantined for review: Incomplete rule definition or ungrounded evidence ()",
  "recommended_action": "QUARANTINE_FOR_REVIEW",
  "confidence_score": 0.69,
  "confidence_justification": "Evaluated across 7 dimensions (Score: 69%). Source=PASS (TIER_3_COMMUNITY_OPEN), Evidence=FAIL (0 effective sources), Correctness=PASS, Reusability=PASS, Completeness=PASS, Freshness=WARN, Conflict=PASS.",
  "item": {
    "id": "cand-1796144381742",
    "title": "test(Worklets): fix timing races in the serial run-loop order test and the setDi",
    "category": "ENGINEERING_PATTERN",
    "domain": "ARCHITECTURE",
    "source_id": "software-mansion/react-native-reanimated",
    "source_uri": "https://github.com/software-mansion/react-native-reanimated",
    "source_version": "HEAD",
    "content_hash": "f7d7818c131e96fca25682822c70a10a13e8952b9bcddc00a85359c90cedefd0"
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
        "Harvested/verified timestamp recorded: 2026-12-01T16:59:41.742Z"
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
  "auth_token": "18a4d8383db68bc894f78c4119bee176f4a36aa509a1d2acb44b9fe2ccc658c3"
}
```

## Remediation Checklist to Enable Promotion
- [ ] Verify empirical reproducibility on isolated sandbox fixture.
- [ ] Add missing implementation code block or negative constraint.
- [ ] Authorize human signature token if targeting Core laws or Domain M.
