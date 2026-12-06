# Candidate Directive: [CD-NQU8] keep iOS display link active between frames

<!-- PROVENANCE_START
{
  "source_repository": "software-mansion/react-native-reanimated",
  "source_url": "https://github.com/software-mansion/react-native-reanimated",
  "source_version": "1cd0ba2b",
  "license": "MIT",
  "timestamp": "2026-12-06T18:08:47.264Z",
  "ai_provider": "zero-clone-structural-synthesizer",
  "generator_version": "2.0.0-universal",
  "learning_id": "learn-github-software-mansion-react-native-reanimated",
  "canonical_classification": "candidate_directive"
}
PROVENANCE_END -->
> **Provenance**: Harvested from [software-mansion/react-native-reanimated](https://github.com/software-mansion/react-native-reanimated) (Revision: `1cd0ba2b`).  
> **License**: MIT | **Timestamp**: `2026-12-06T18:08:47.264Z`  
> **Learning ID**: `learn-github-software-mansion-react-native-reanimated`


## Lifecycle Status
- **Current Status**: `STAGED_FOR_REVIEW`
- **Rejection / Holding Reason**: Quarantined for review: Incomplete rule definition or ungrounded evidence ()
- **Retry Eligibility**: `YES`
- **Candidate Domain**: Domain G

## Original Learning Payload (100% Preserved)
**RULE**:
When implementing operations in `apps/common-app/runtime-tests/worklets/tests/runLoop/idleFrames.test.tsx`, engineers MUST enforce rigorous boundary validation, safe state transitions, and memory/concurrency invariants as established by production defect remediation in software-mansion/react-native-reanimated. All inputs crossing module boundaries must be explicitly verified before state persistence.

**WHY**:
Prevents defects observed in production commit `ee3d2ca0`: Worklets): keep iOS display link active between frames. Unvalidated execution paths cause runtime exceptions, race conditions, and silent state corruption under concurrent workloads.

**WHEN TO APPLY**:
Subsystems managing TypeScript data structures, boundary deserialization, API parsing, or resource lifecycles matching `apps/common-app/runtime-tests/worklets/tests/runLoop/idleFrames.test.tsx`.

**VERIFIED IMPLEMENTATION PATTERN**:
```typescript
// Verified production-grade fix pattern:
import { Platform } from 'react-native';
import {
  createSynchronizable,
  runOnUISync,
  scheduleOnRN,
  scheduleOnUI,
} from 'react-native-worklets';
import {
  describe,
  expect,
  expectEventually,
  test,
} from '../../../ReJest/RuntimeTestsApi';
const IDLE_FRAMES_BEFORE_PAUSE = 4;

type AnimationFrameQueueTestGlobal = typeof globalThis & {
  __startAnimationFrameQueueTestProbe: (
    displayLinkCounter: object,
    referenceCounter: object,
    publicationCounter: object,
    publicationGate: object,
    publicationOutcome: object
  ) => void;
  __stopAnimationFrameQueueTestProbe: () => void;
  __testOriginalNativeRequestAnimationFrame?: typeof globalThis.__nativeRequestAnimationFrame;
};
  const iosTest = Platform.OS === 'ios' ? test : test.skip;
  iosTest('pauses after four idle frames and resumes', async () => {
    await sleepOnRN(SETTLE_MS);

    const displayLinkTicks = createSynchronizable(0, { fixedType: true });
    const referenceTicks = createSynchronizable(0, { fixedType: true });
    const publicationAttempts = createSynchronizable(0, { fixedType: true });
    const publicationGate = createSynchronizable(0, { fixedType: true });
    const publicationOutcome = c
```

**NEGATIVE CONSTRAINT**:
```typescript
// Induced defect failure mode:
import { runOnUISync, scheduleOnRN, scheduleOnUI } from 'react-native-worklets';
import { describe, expect, test } from '../../../ReJest/RuntimeTestsApi';
```

**VERIFICATION METHOD**:
Automated regression test asserting that input states reproducing defect `ee3d2ca0` are properly handled with clean fallback behavior.

## Quality Gate Validation Dimensions
```json
{
  "validator_version": "0.1.0",
  "validated_at": "2026-12-06T18:08:47.262Z",
  "decision": "NEEDS_REVIEW",
  "decision_reason": "Quarantined for review: Incomplete rule definition or ungrounded evidence ()",
  "recommended_action": "QUARANTINE_FOR_REVIEW",
  "confidence_score": 0.69,
  "confidence_justification": "Evaluated across 7 dimensions (Score: 69%). Source=PASS (TIER_3_COMMUNITY_OPEN), Evidence=FAIL (0 effective sources), Correctness=PASS, Reusability=PASS, Completeness=PASS, Freshness=WARN, Conflict=PASS.",
  "item": {
    "id": "cand-1796580527262",
    "title": "keep iOS display link active between frames",
    "category": "ENGINEERING_PATTERN",
    "domain": "ARCHITECTURE",
    "source_id": "software-mansion/react-native-reanimated",
    "source_uri": "https://github.com/software-mansion/react-native-reanimated",
    "source_version": "HEAD",
    "content_hash": "3cc6d5437f3515eaf5c26e7205d6c69d30864126b29f295673af9fe4e3da3811"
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
        "Harvested/verified timestamp recorded: 2026-12-06T18:08:47.262Z"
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
  "auth_token": "466677fad78670dd24574a7a5c359d840cdf957bee672822c944a4faf88988d7"
}
```

## Remediation Checklist to Enable Promotion
- [ ] Verify empirical reproducibility on isolated sandbox fixture.
- [ ] Add missing implementation code block or negative constraint.
- [ ] Authorize human signature token if targeting Core laws or Domain M.
