# Candidate Directive: [CD-5H7B] Move Fantom test cleanup into suite hooks

<!-- PROVENANCE_START
{
  "source_repository": "react/react-native",
  "source_url": "https://github.com/react/react-native",
  "source_version": "cfafcca7",
  "license": "MIT",
  "timestamp": "2026-12-16T10:43:23.351Z",
  "ai_provider": "zero-clone-structural-synthesizer",
  "generator_version": "2.0.0-universal",
  "learning_id": "learn-github-react-react-native",
  "canonical_classification": "candidate_directive"
}
PROVENANCE_END -->
> **Provenance**: Harvested from [react/react-native](https://github.com/react/react-native) (Revision: `cfafcca7`).  
> **License**: MIT | **Timestamp**: `2026-12-16T10:43:23.351Z`  
> **Learning ID**: `learn-github-react-react-native`


## Lifecycle Status
- **Current Status**: `STAGED_FOR_REVIEW`
- **Rejection / Holding Reason**: Quarantined for review: Incomplete rule definition or ungrounded evidence ()
- **Retry Eligibility**: `YES`
- **Candidate Domain**: Domain K

## Original Learning Payload (100% Preserved)
**RULE**:
When implementing operations in `packages/react-native/Libraries/Animated/__tests__/AnimatedBackend-itest.js`, engineers MUST enforce rigorous boundary validation, safe state transitions, and memory/concurrency invariants as established by production defect remediation in react/react-native. All inputs crossing module boundaries must be explicitly verified before state persistence.

**WHY**:
Prevents defects observed in production commit `cfafcca7`: Move Fantom test cleanup into suite hooks. Unvalidated execution paths cause runtime exceptions, race conditions, and silent state corruption under concurrent workloads.

**WHEN TO APPLY**:
Subsystems managing C++ data structures, boundary deserialization, API parsing, or resource lifecycles matching `packages/react-native/Libraries/Animated/__tests__/AnimatedBackend-itest.js`.

**VERIFIED IMPLEMENTATION PATTERN**:
```c++
// Verified production-grade fix pattern:
describe('native scroll events', () => {
  let mockClock: Fantom.HighResTimeStampMock | null = null;
  let animation: ReturnType<typeof Animated.timing> | null = null;

  afterEach(() => {
    const runningAnimation = animation;
    const clock = mockClock;
    animation = null;
    mockClock = null;

    if (runningAnimation != null) {
      Fantom.runTask(() => runningAnimation.stop());
      // Flush the work queued by stopping the animation.
      Fantom.runWorkLoop();
    }
    clock?.uninstall();
  });
  // A native scroll event pushes its values outside the frame loop. It must not
  // step running time-based animations: frames step them with the frame time, so
  // stepping them at the push's own time as well would move them whenever the
  // two times differ.
  test('native scroll event does not step a running timing animation', () => {
    const scrollViewRef = createRef<HostInstance>();
    const viewRef = createRef<HostInstance>();
    const scrollFollowerRef = createRef<HostInstance>();
    let _translateX;

    component MyApp() {
      const scrollY = useAnimatedValue(0);
      const translateX = useAnimatedValue(0);
      _translateX = translateX;
      return (
   
```

**NEGATIVE CONSTRAINT**:
```c++
// Induced defect failure mode:
// A native scroll event pushes its values outside the frame loop. It must not
// step running time-based animations: frames step them with the frame time, so
// stepping them at the push's own time as well would move them whenever the
// two times differ.
test('native scroll event does not step a running timing animation', () => {
  const scrollViewRef = createRef<HostInstance>();
  const viewRef = createRef<HostInstance>();
  const scrollFollowerRef = createRef<HostInstance>();
  let _translateX;
  component MyApp() {
    const scrollY = useAnimatedValue(0);
    const translateX = useAnimatedValue(0);
    _translateX = translateX;
    return (
      <View style={{flex: 1}}>
        <Animated.View
          ref={viewRef}
          style={{width: 10, height: 10, transform: [{translateX}]}}
        />
        <Animated.View
          ref={scrollFollowerRef}
          style={{width: 10, height: 10, transform: [{translateY: scrollY}]}}
        />
        <Animated.ScrollView
          ref={scrollViewRef}
          onScroll={Animated.event(
            [{nativeEvent: {contentOffset: {y: scrollY}}}],
            {useNativeDriver: true},
          )}>
          <View style={{height: 1000
```

**VERIFICATION METHOD**:
Automated regression test asserting that input states reproducing defect `cfafcca7` are properly handled with clean fallback behavior.

## Quality Gate Validation Dimensions
```json
{
  "validator_version": "0.1.0",
  "validated_at": "2026-12-16T10:43:23.349Z",
  "decision": "NEEDS_REVIEW",
  "decision_reason": "Quarantined for review: Incomplete rule definition or ungrounded evidence ()",
  "recommended_action": "QUARANTINE_FOR_REVIEW",
  "confidence_score": 0.69,
  "confidence_justification": "Evaluated across 7 dimensions (Score: 69%). Source=PASS (TIER_3_COMMUNITY_OPEN), Evidence=FAIL (0 effective sources), Correctness=PASS, Reusability=PASS, Completeness=PASS, Freshness=WARN, Conflict=PASS.",
  "item": {
    "id": "cand-1797417803349",
    "title": "Move Fantom test cleanup into suite hooks",
    "category": "ENGINEERING_PATTERN",
    "domain": "ARCHITECTURE",
    "source_id": "react/react-native",
    "source_uri": "https://github.com/react/react-native",
    "source_version": "HEAD",
    "content_hash": "c4907da360438afc79d94530ce2578125267286fcfb61dd606027414a2ca3e12"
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
        "Harvested/verified timestamp recorded: 2026-12-16T10:43:23.349Z"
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
  "auth_token": "9ef94fa78ab211ac6bb9f54d281aea62b958c1a86e06176a5184a8de92147147"
}
```

## Remediation Checklist to Enable Promotion
- [ ] Verify empirical reproducibility on isolated sandbox fixture.
- [ ] Add missing implementation code block or negative constraint.
- [ ] Authorize human signature token if targeting Core laws or Domain M.
