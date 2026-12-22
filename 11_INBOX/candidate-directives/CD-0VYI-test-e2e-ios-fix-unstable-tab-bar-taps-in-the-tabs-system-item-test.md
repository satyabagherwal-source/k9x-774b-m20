# Candidate Directive: [CD-0VYI] test(e2e, iOS): fix unstable tab bar taps in the tabs system-item test

<!-- PROVENANCE_START
{
  "source_repository": "software-mansion-react-native-screens-learnings",
  "source_url": "unknown",
  "source_version": "HEAD",
  "license": "Open-Source",
  "timestamp": "2026-12-22T23:25:39.986Z",
  "ai_provider": "universal-multi-artifact-distributor",
  "generator_version": "2.0.0-universal",
  "learning_id": "LEARN-EVO-software-mansion-react-native-screens-learnings",
  "canonical_classification": "candidate_directive"
}
PROVENANCE_END -->
> **Provenance**: Harvested from [software-mansion-react-native-screens-learnings](unknown) (Revision: `HEAD`).  
> **License**: Open-Source | **Timestamp**: `2026-12-22T23:25:39.986Z`  
> **Learning ID**: `LEARN-EVO-software-mansion-react-native-screens-learnings`


## Lifecycle Status
- **Current Status**: `QUARANTINED_REJECT`
- **Rejection / Holding Reason**: Rejected fail-closed: MISSING_SOURCE_URI: Knowledge has no source URL or locator; NO_EVIDENCE_RECORDS: Knowledge item has zero associated evidence records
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

## Quality Gate Validation Dimensions
```json
{
  "validator_version": "0.1.0",
  "validated_at": "2026-12-22T23:25:40.168Z",
  "decision": "REJECT",
  "decision_reason": "Rejected fail-closed: MISSING_SOURCE_URI: Knowledge has no source URL or locator; NO_EVIDENCE_RECORDS: Knowledge item has zero associated evidence records",
  "recommended_action": "REJECT_FAIL_CLOSED",
  "confidence_score": 0,
  "confidence_justification": "Evaluated across 7 dimensions (Score: 0%). Source=FAIL (UNTRUSTED_EXTERNAL), Evidence=WARN (0 effective sources), Correctness=PASS, Reusability=PASS, Completeness=PASS, Freshness=WARN, Conflict=PASS.",
  "item": {
    "id": "cand-1797981940167",
    "title": "test(e2e, iOS): fix unstable tab bar taps in the tabs system-item test",
    "category": "ENGINEERING_PATTERN",
    "domain": "ARCHITECTURE",
    "source_id": "software-mansion-react-native-screens-learnings",
    "source_uri": "",
    "source_version": "HEAD",
    "content_hash": "fbacbb176a88e04b5486302771630488fdb1143a1c3f0fdb19cb3482d6e79379"
  },
  "evidence_fingerprint": "NO_EVIDENCE",
  "dimensions": {
    "source_reliability": {
      "status": "FAIL",
      "score": 0,
      "tier": "UNTRUSTED_EXTERNAL",
      "findings": [
        "MISSING_SOURCE_URI: Knowledge has no source URL or locator"
      ],
      "details": [
        "Source is completely untraceable; origin cannot be verified."
      ]
    },
    "evidence_quality": {
      "status": "WARN",
      "score": 0.2,
      "corroboration_tier": "INDEPENDENCE_UNVERIFIED",
      "effective_sources": 0,
      "direct_evidence_ratio": 0,
      "findings": [
        "NO_EVIDENCE_RECORDS: Knowledge item has zero associated evidence records"
      ],
      "details": [
        "Claim is uncorroborated; relies solely on raw unverified source text."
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
        "Harvested/verified timestamp recorded: 2026-12-22T23:25:40.168Z"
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
    "Source provenance",
    "Empirical evidence records"
  ],
  "limitations": [
    "Staleness risk: MEDIUM"
  ],
  "evidence_references": [],
  "auth_token": "06b0dd0f13fbc1c5c4bf9683f65c1c54ebe956d432c47d32cefc95d3291c101e"
}
```

## Remediation Checklist to Enable Promotion
- [ ] Verify empirical reproducibility on isolated sandbox fixture.
- [ ] Add missing implementation code block or negative constraint.
- [ ] Authorize human signature token if targeting Core laws or Domain M.
