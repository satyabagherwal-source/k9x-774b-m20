# Candidate Directive: [CD-03DQ] test(e2e, iOS): fix unstable tab bar taps in the tabs system-item test

<!-- PROVENANCE_START
{
  "source_repository": "software-mansion/react-native-screens",
  "source_url": "https://github.com/software-mansion/react-native-screens",
  "source_version": "44c6c209",
  "license": "MIT",
  "timestamp": "2026-12-22T23:25:03.134Z",
  "ai_provider": "zero-clone-structural-synthesizer",
  "generator_version": "2.0.0-universal",
  "learning_id": "learn-github-software-mansion-react-native-screens",
  "canonical_classification": "candidate_directive"
}
PROVENANCE_END -->
> **Provenance**: Harvested from [software-mansion/react-native-screens](https://github.com/software-mansion/react-native-screens) (Revision: `44c6c209`).  
> **License**: MIT | **Timestamp**: `2026-12-22T23:25:03.134Z`  
> **Learning ID**: `learn-github-software-mansion-react-native-screens`


## Lifecycle Status
- **Current Status**: `STAGED_FOR_REVIEW`
- **Rejection / Holding Reason**: Quarantined for review: Incomplete rule definition or ungrounded evidence ()
- **Retry Eligibility**: `YES`
- **Candidate Domain**: Domain K

## Original Learning Payload (100% Preserved)
**RULE**:
When implementing operations in `FabricExample/e2e/single-feature-tests/tabs/test-tabs-system-item-ios.e2e.ts`, engineers MUST enforce rigorous boundary validation, safe state transitions, and memory/concurrency invariants as established by production defect remediation in software-mansion/react-native-screens. All inputs crossing module boundaries must be explicitly verified before state persistence.

**WHY**:
Prevents defects observed in production commit `ca5ed15f`: test(e2e, iOS): fix unstable tab bar taps in the tabs system-item test. Unvalidated execution paths cause runtime exceptions, race conditions, and silent state corruption under concurrent workloads.

**WHEN TO APPLY**:
Subsystems managing TypeScript data structures, boundary deserialization, API parsing, or resource lifecycles matching `FabricExample/e2e/single-feature-tests/tabs/test-tabs-system-item-ios.e2e.ts`.

**VERIFIED IMPLEMENTATION PATTERN**:
```typescript
// Verified production-grade fix pattern:
  CLASS_NAME_UI_LABEL,
import {
  CLASS_NAME_UI_TAB_BAR_BUTTON,
  getTabBarAttributes,
  tabBarButtonIOS,
} from '@e2e/framework/tab-bar';
 * On iOS 26+, tap a point of the `UITabBar`: Detox finds the `_UITabButton`
 * not hittable at times, and `device.tap(point)` runs `xcodebuild` per call.
    const tabBar = await getTabBarAttributes();
    await element(by.type(CLASS_NAME_UI_TAB_BAR))
      .atIndex(0)
      .tap({
        x: item.frame.x - tabBar.frame.x + item.frame.width / 2,
        y: item.frame.y - tabBar.frame.y + item.frame.height / 2,
      });
/**
 * Detox reports a drawn title label as not visible, so the size decides. A
 * detached item has only a 0 x 0 label; an item in place also has sized ones.
 */
async function isSearchItemTitleShown(title: string): Promise<boolean> {
  const labels = await getMatches(
    by
      .type(CLASS_NAME_UI_LABEL)
      .and(by.label(title))
      .withAncestor(by.type(CLASS_NAME_UI_TAB_BAR_BUTTON)),
  );
  return labels.some(({ frame }) => frame.width > 0 && frame.height > 0);
}

      if (isIOSVersionAtLeast(`26.0`)) {
        jestExpect(await isSearchItemTitleShown('Search')).toBe(
          !shouldMoveTabBarItemOnRuntimeSearchSwi
```

**NEGATIVE CONSTRAINT**:
```typescript
// Induced defect failure mode:
import { tapWithinFrame } from '@e2e/framework/gestures';
import { tabBarButtonIOS } from '@e2e/framework/tab-bar';
 * Taps the first tab bar item matched by `matcher`. On iOS 26+ the tap goes by
 * coordinates: Detox's visibility check intermittently rejects the Liquid
 * Glass `_UITabButton` ("View is not hittable at its visible point").
    await tapWithinFrame(item.frame);
      if (!isIOSVersionAtLeast(`26.0`)) {
```

**VERIFICATION METHOD**:
Automated regression test asserting that input states reproducing defect `ca5ed15f` are properly handled with clean fallback behavior.

## Quality Gate Validation Dimensions
```json
{
  "validator_version": "0.1.0",
  "validated_at": "2026-12-22T23:25:03.132Z",
  "decision": "NEEDS_REVIEW",
  "decision_reason": "Quarantined for review: Incomplete rule definition or ungrounded evidence ()",
  "recommended_action": "QUARANTINE_FOR_REVIEW",
  "confidence_score": 0.69,
  "confidence_justification": "Evaluated across 7 dimensions (Score: 69%). Source=PASS (TIER_3_COMMUNITY_OPEN), Evidence=FAIL (0 effective sources), Correctness=PASS, Reusability=PASS, Completeness=PASS, Freshness=WARN, Conflict=PASS.",
  "item": {
    "id": "cand-1797981903132",
    "title": "test(e2e, iOS): fix unstable tab bar taps in the tabs system-item test",
    "category": "ENGINEERING_PATTERN",
    "domain": "ARCHITECTURE",
    "source_id": "software-mansion/react-native-screens",
    "source_uri": "https://github.com/software-mansion/react-native-screens",
    "source_version": "HEAD",
    "content_hash": "d2263196a26f5c3adb9f1ba27a42de7c0fe42dbf89528a0e6a533a702e30e60c"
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
        "Harvested/verified timestamp recorded: 2026-12-22T23:25:03.132Z"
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
  "auth_token": "287506320617efe8a6d3f5979b82916ebb20b3ac47c64f774edf6b3405f2d3fe"
}
```

## Remediation Checklist to Enable Promotion
- [ ] Verify empirical reproducibility on isolated sandbox fixture.
- [ ] Add missing implementation code block or negative constraint.
- [ ] Authorize human signature token if targeting Core laws or Domain M.
