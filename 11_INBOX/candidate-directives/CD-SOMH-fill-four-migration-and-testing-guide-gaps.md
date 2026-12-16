# Candidate Directive: [CD-SOMH] fill four migration and testing guide gaps

<!-- PROVENANCE_START
{
  "source_repository": "callstack/react-native-paper",
  "source_url": "https://github.com/callstack/react-native-paper",
  "source_version": "adcc953d",
  "license": "MIT",
  "timestamp": "2026-12-16T18:01:20.297Z",
  "ai_provider": "zero-clone-structural-synthesizer",
  "generator_version": "2.0.0-universal",
  "learning_id": "learn-github-callstack-react-native-paper",
  "canonical_classification": "candidate_directive"
}
PROVENANCE_END -->
> **Provenance**: Harvested from [callstack/react-native-paper](https://github.com/callstack/react-native-paper) (Revision: `adcc953d`).  
> **License**: MIT | **Timestamp**: `2026-12-16T18:01:20.297Z`  
> **Learning ID**: `learn-github-callstack-react-native-paper`


## Lifecycle Status
- **Current Status**: `STAGED_FOR_REVIEW`
- **Rejection / Holding Reason**: Quarantined for review: Incomplete rule definition or ungrounded evidence ()
- **Retry Eligibility**: `YES`
- **Candidate Domain**: Domain I

## Original Learning Payload (100% Preserved)
**RULE**:
When implementing operations in `docs/6.x/docs/guides/migration.md`, engineers MUST enforce rigorous boundary validation, safe state transitions, and memory/concurrency invariants as established by production defect remediation in callstack/react-native-paper. All inputs crossing module boundaries must be explicitly verified before state persistence.

**WHY**:
Prevents defects observed in production commit `8a2111af`: docs: fill four migration and testing guide gaps. Unvalidated execution paths cause runtime exceptions, race conditions, and silent state corruption under concurrent workloads.

**WHEN TO APPLY**:
Subsystems managing TypeScript data structures, boundary deserialization, API parsing, or resource lifecycles matching `docs/6.x/docs/guides/migration.md`.

**VERIFIED IMPLEMENTATION PATTERN**:
```typescript
// Verified production-grade fix pattern:
| `extraLarge`     | 28      | 7              | `Dialog`, `Searchbar` (`mode="contained"`)     |
`rippleColor` can't make the pressed layer stronger than the Material Design 3 opacity, since the opacity multiplies its alpha. To keep a 5.x ripple that was stronger, pass an `underlayColor` for iOS, which is drawn as it is, and a `background` with its own `alpha` for Android: the opacity only fills in an `alpha` that the `background` doesn't set. On React Native 0.85 or older, that `alpha` goes into the color instead. The `background` replaces the ripple that `TouchableRipple` builds from its props, so set `borderless` and `foreground` in it if you need them. On web, which uses only `rippleColor`, there is no way to make the pressed layer stronger.

```diff
-<TouchableRipple rippleColor="rgba(203, 218, 241, 0.3)" onPress={onPress}>
+<TouchableRipple
+  rippleColor="rgb(203, 218, 241)"
+  underlayColor="rgba(203, 218, 241, 0.3)"
+  background={{ color: 'rgb(203, 218, 241)', alpha: 0.3 }}
+  onPress={onPress}
+>
```

```

**NEGATIVE CONSTRAINT**:
```typescript
// Induced defect failure mode:
| `extraLarge`     | 28      | 7              | `Dialog`, `Searchbar` (`mode="bar"`)           |
```

**VERIFICATION METHOD**:
Automated regression test asserting that input states reproducing defect `8a2111af` are properly handled with clean fallback behavior.

## Quality Gate Validation Dimensions
```json
{
  "validator_version": "0.1.0",
  "validated_at": "2026-12-16T18:01:20.295Z",
  "decision": "NEEDS_REVIEW",
  "decision_reason": "Quarantined for review: Incomplete rule definition or ungrounded evidence ()",
  "recommended_action": "QUARANTINE_FOR_REVIEW",
  "confidence_score": 0.69,
  "confidence_justification": "Evaluated across 7 dimensions (Score: 69%). Source=PASS (TIER_3_COMMUNITY_OPEN), Evidence=FAIL (0 effective sources), Correctness=PASS, Reusability=PASS, Completeness=PASS, Freshness=WARN, Conflict=PASS.",
  "item": {
    "id": "cand-1797444080295",
    "title": "fill four migration and testing guide gaps",
    "category": "ENGINEERING_PATTERN",
    "domain": "ARCHITECTURE",
    "source_id": "callstack/react-native-paper",
    "source_uri": "https://github.com/callstack/react-native-paper",
    "source_version": "HEAD",
    "content_hash": "46c6d8415ee9604e46aa3ff4807aa3d7230f80b10691e5049b8f5c49a54c812b"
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
        "Harvested/verified timestamp recorded: 2026-12-16T18:01:20.295Z"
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
  "auth_token": "cea2f73e12561137ca02d697f007095ebfdeecdb1fe6e19ee00e6bf2a0017aa1"
}
```

## Remediation Checklist to Enable Promotion
- [ ] Verify empirical reproducibility on isolated sandbox fixture.
- [ ] Add missing implementation code block or negative constraint.
- [ ] Authorize human signature token if targeting Core laws or Domain M.
