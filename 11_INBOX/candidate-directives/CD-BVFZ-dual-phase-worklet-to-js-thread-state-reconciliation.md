# Candidate Directive: [CD-BVFZ] Dual-Phase Worklet-to-JS Thread State Reconciliation

<!-- PROVENANCE_START
{
  "source_repository": "czy0729-bangumi-learnings",
  "source_url": "unknown",
  "source_version": "HEAD",
  "license": "Open-Source",
  "timestamp": "2026-12-31T09:35:26.225Z",
  "ai_provider": "universal-multi-artifact-distributor",
  "generator_version": "2.0.0-universal",
  "learning_id": "LEARN-EVO-czy0729-bangumi-learnings",
  "canonical_classification": "candidate_directive"
}
PROVENANCE_END -->
> **Provenance**: Harvested from [czy0729-bangumi-learnings](unknown) (Revision: `HEAD`).  
> **License**: Open-Source | **Timestamp**: `2026-12-31T09:35:26.225Z`  
> **Learning ID**: `LEARN-EVO-czy0729-bangumi-learnings`


## Lifecycle Status
- **Current Status**: `QUARANTINED_REJECT`
- **Rejection / Holding Reason**: Rejected fail-closed: MISSING_SOURCE_URI: Knowledge has no source URL or locator; NO_EVIDENCE_RECORDS: Knowledge item has zero associated evidence records
- **Retry Eligibility**: `YES`
- **Candidate Domain**: Domain G

## Original Learning Payload (100% Preserved)
**RULE**:
When coordinating gesture animations or physics simulations on the UI thread (via worklets/native drivers) with React component state destruction, unmounting, or navigation dismissal, the component MUST assign a monotonic session identifier (`session.value = ++sequence.current`), MUST gate JS execution behind thread boundaries using an asynchronous bridge (`scheduleOnRN`), and MUST verify the session validity and component mount flag (`unmountedRef.current`) before mutating React state.

**WHY**:
Reanimated worklets execute concurrently on the native UI thread, decoupled from the React commit cycle on the JavaScript thread. When a user drags a gesture (such as an ActionSheet or Accordion) to dismiss it, the worklet signals completion. If the user rapidly re-opens the sheet before the JS thread processes the hide transition, a race condition occurs: the delayed completion callback executes on the JS thread and calls `setShow(false)`, unmounting the freshly opened sheet. Furthermore, if the component unmounts while the worklet is executing, invoking unmounted state setters causes memory leaks and React warning traps.

**WHEN TO APPLY**:
Apply to any cross-platform animation/gesture orchestration (React Native Reanimated, Flutter Platform Views, Web WebGL/WebWorker-to-DOM bridges) where completion worklets trigger React lifecycle transitions (`setState`, unmounting, navigation popping).

**VERIFIED IMPLEMENTATION PATTERN**:
```typescript
// Production pattern extracted from ActionSheet & Accordion hooks
import { useCallback, useEffect, useLayoutEffect, useRef, useState } from 'react'
import { cancelAnimation, useSharedValue, withTiming } from 'react-native-reanimated'

export function useSessionOrchestrator(
  isOpen: boolean,
  onDismissFinished?: () => void
) {
  const [rendered, setRendered] = useState(isOpen)
  const unmountedRef = useRef(false)
  const sequence = useRef(0)
  const currentSession = useRef(0)
  const session = useSharedValue(0)
  const animProgress = useSharedValue(isOpen ? 1 : 0)

  // Stable callback bridge from Worklet to JS thread
  const finishClose = useCallback((id: number) => {
    // ABORT if component unmounted or session superseded by a new gesture/open request
    if (unmountedRef.current || currentSession.current !== -id) return
    currentSession.current = 0
    setRendered(false)
    onDismissFinished?.()
  }, [onDismissFinished])

  useLayoutEffect(() => {
    if (!isOpen) {
      if (currentSession.current <= 0) return
      const id = currentSession.current
      currentSession.current = -id // Mark as closing under session ID
      session.value = -id

      animProgress.value = withTiming(0, { duration: 200 }, (finished) => {
        'worklet'
        if (finished) {
          // Bridge to JS thread with strict session parameter
          runOnJS(finishClose)(id)
        }
      })

## Quality Gate Validation Dimensions
```json
{
  "validator_version": "0.1.0",
  "validated_at": "2026-12-31T09:35:26.446Z",
  "decision": "REJECT",
  "decision_reason": "Rejected fail-closed: MISSING_SOURCE_URI: Knowledge has no source URL or locator; NO_EVIDENCE_RECORDS: Knowledge item has zero associated evidence records",
  "recommended_action": "REJECT_FAIL_CLOSED",
  "confidence_score": 0,
  "confidence_justification": "Evaluated across 7 dimensions (Score: 0%). Source=FAIL (UNTRUSTED_EXTERNAL), Evidence=WARN (0 effective sources), Correctness=PASS, Reusability=PASS, Completeness=PASS, Freshness=WARN, Conflict=PASS.",
  "item": {
    "id": "cand-1798709726445",
    "title": "Dual-Phase Worklet-to-JS Thread State Reconciliation",
    "category": "ENGINEERING_PATTERN",
    "domain": "ARCHITECTURE",
    "source_id": "czy0729-bangumi-learnings",
    "source_uri": "",
    "source_version": "HEAD",
    "content_hash": "64c8d0939c209492bd87152efe649d80942046a5570b79f98da43e3ec09340a3"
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
        "Expresses generalized engineering invariants (2 architectural markers)",
        "Explicit WHEN TO APPLY scope defined"
      ]
    },
    "completeness": {
      "status": "PASS",
      "score": 0.85,
      "has_rule": true,
      "has_why": true,
      "has_when": true,
      "missing_fields": [],
      "details": [
        "Preserves normative RULE declaration",
        "Preserves technical rationale (WHY)",
        "Preserves operational boundary (WHEN TO APPLY)"
      ]
    },
    "freshness": {
      "status": "WARN",
      "score": 1,
      "staleness_risk": "MEDIUM",
      "findings": [],
      "details": [
        "Free of known deprecated runtimes (Python 2, Node < 14, Webpack 1-3, React < 16)",
        "Harvested/verified timestamp recorded: 2026-12-31T09:35:26.446Z"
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
  "auth_token": "fdfb662d43cdfd80f7242f577c987d5465bcf6ce9dda87a9c47df52c7f27a003"
}
```

## Remediation Checklist to Enable Promotion
- [ ] Verify empirical reproducibility on isolated sandbox fixture.
- [ ] Add missing implementation code block or negative constraint.
- [ ] Authorize human signature token if targeting Core laws or Domain M.
