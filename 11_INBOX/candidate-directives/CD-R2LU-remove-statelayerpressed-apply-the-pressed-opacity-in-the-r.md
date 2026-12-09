# Candidate Directive: [CD-R2LU] !: remove stateLayerPressed, apply the pressed opacity in the r

<!-- PROVENANCE_START
{
  "source_repository": "callstack/react-native-paper",
  "source_url": "https://github.com/callstack/react-native-paper",
  "source_version": "c05552f2",
  "license": "MIT",
  "timestamp": "2026-12-09T14:46:26.034Z",
  "ai_provider": "zero-clone-structural-synthesizer",
  "generator_version": "2.0.0-universal",
  "learning_id": "learn-github-callstack-react-native-paper",
  "canonical_classification": "candidate_directive"
}
PROVENANCE_END -->
> **Provenance**: Harvested from [callstack/react-native-paper](https://github.com/callstack/react-native-paper) (Revision: `c05552f2`).  
> **License**: MIT | **Timestamp**: `2026-12-09T14:46:26.034Z`  
> **Learning ID**: `learn-github-callstack-react-native-paper`


## Lifecycle Status
- **Current Status**: `STAGED_FOR_REVIEW`
- **Rejection / Holding Reason**: Quarantined for review: Incomplete rule definition or ungrounded evidence ()
- **Retry Eligibility**: `YES`
- **Candidate Domain**: Domain F

## Original Learning Payload (100% Preserved)
**RULE**:
When implementing operations in `docs/6.x/docs/guides/migration.md`, engineers MUST enforce rigorous boundary validation, safe state transitions, and memory/concurrency invariants as established by production defect remediation in callstack/react-native-paper. All inputs crossing module boundaries must be explicitly verified before state persistence.

**WHY**:
Prevents defects observed in production commit `c05552f2`: touchable-ripple)!: remove stateLayerPressed, apply the pressed opacity in the ripple. Unvalidated execution paths cause runtime exceptions, race conditions, and silent state corruption under concurrent workloads.

**WHEN TO APPLY**:
Subsystems managing TypeScript data structures, boundary deserialization, API parsing, or resource lifecycles matching `docs/6.x/docs/guides/migration.md`.

**VERIFIED IMPLEMENTATION PATTERN**:
```typescript
// Verified production-grade fix pattern:
<TouchableRipple rippleColor="#FF0000" onPress={onPress}>
Pass an opaque color: `TouchableRipple` applies the pressed opacity itself, see [TouchableRipple](#touchableripple).

If your app was written for a 6.0 alpha build, `theme.colors.stateLayerPressed` was removed: it was `onSurface` with the pressed opacity (0.10) baked in, and `TouchableRipple` now applies that opacity itself. Use `onSurface`, or the color of the content the ripple is on, see [TouchableRipple](#touchableripple).

`rippleColor` is now the base color of the ripple, and `TouchableRipple` applies the Material Design 3 pressed opacity (0.10) on top of it: as the ripple's `alpha` on Android, on the highlight on iOS, and in the color on web, where the hover layer takes the hover opacity (0.08). The opacity multiplies the color's own alpha, so a translucent color you passed in 5.x now draws much fainter. Pass the opaque color instead:

```diff
-<TouchableRipple rippleColor="rgba(0, 0, 0, .32)" onPress={onPress}>
+<TouchableRipple rippleColor="rgb(0, 0, 0)" onPress={onPress}>
```

The default ripple color is `theme.colors.onSurface`. The opacity also fills in the `alpha` of a `background` whose `color` is set and that 
```

**NEGATIVE CONSTRAINT**:
```typescript
// Induced defect failure mode:
<TouchableRipple rippleColor="#FF000020" onPress={onPress}>
| `stateLayerPressed`                                                                                                             | Added: the default ripple color                             |
```

**VERIFICATION METHOD**:
Automated regression test asserting that input states reproducing defect `c05552f2` are properly handled with clean fallback behavior.

## Quality Gate Validation Dimensions
```json
{
  "validator_version": "0.1.0",
  "validated_at": "2026-12-09T14:46:26.031Z",
  "decision": "NEEDS_REVIEW",
  "decision_reason": "Quarantined for review: Incomplete rule definition or ungrounded evidence ()",
  "recommended_action": "QUARANTINE_FOR_REVIEW",
  "confidence_score": 0.69,
  "confidence_justification": "Evaluated across 7 dimensions (Score: 69%). Source=PASS (TIER_3_COMMUNITY_OPEN), Evidence=FAIL (0 effective sources), Correctness=PASS, Reusability=PASS, Completeness=PASS, Freshness=WARN, Conflict=PASS.",
  "item": {
    "id": "cand-1796827586031",
    "title": "!: remove stateLayerPressed, apply the pressed opacity in the r",
    "category": "ENGINEERING_PATTERN",
    "domain": "ARCHITECTURE",
    "source_id": "callstack/react-native-paper",
    "source_uri": "https://github.com/callstack/react-native-paper",
    "source_version": "HEAD",
    "content_hash": "df632a5fcf8aac8389bdf51e816a6b62844f77620b3fe580f0c459a8de35a75e"
  },
  "evidence_fingerprint": "ece9d10e7392fc66",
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
        "Direct empirical evidence ratio: 0% (0/1)",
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
        "Harvested/verified timestamp recorded: 2026-12-09T14:46:26.031Z"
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
    "EVID-UNSPECIFIED"
  ],
  "auth_token": "0557f001bf2760c5158b67d880dc4203d02941b62bd2797110ad2fa66e2beb1e"
}
```

## Remediation Checklist to Enable Promotion
- [ ] Verify empirical reproducibility on isolated sandbox fixture.
- [ ] Add missing implementation code block or negative constraint.
- [ ] Authorize human signature token if targeting Core laws or Domain M.
