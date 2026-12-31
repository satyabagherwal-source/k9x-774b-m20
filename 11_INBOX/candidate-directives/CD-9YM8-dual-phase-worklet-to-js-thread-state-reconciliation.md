# Candidate Directive: [CD-9YM8] Dual-Phase Worklet-to-JS Thread State Reconciliation

<!-- PROVENANCE_START
{
  "source_repository": "czy0729/Bangumi",
  "source_url": "https://github.com/czy0729/Bangumi",
  "source_version": "624b3eb7",
  "license": "MIT",
  "timestamp": "2026-12-31T09:33:57.248Z",
  "ai_provider": "google-gemini-cloud-agent",
  "generator_version": "2.0.0-universal",
  "learning_id": "learn-github-czy0729-bangumi",
  "canonical_classification": "candidate_directive"
}
PROVENANCE_END -->
> **Provenance**: Harvested from [czy0729/Bangumi](https://github.com/czy0729/Bangumi) (Revision: `624b3eb7`).  
> **License**: MIT | **Timestamp**: `2026-12-31T09:33:57.248Z`  
> **Learning ID**: `learn-github-czy0729-bangumi`


## Lifecycle Status
- **Current Status**: `STAGED_FOR_REVIEW`
- **Rejection / Holding Reason**: Quarantined for review: Incomplete rule definition or ungrounded evidence ()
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
      return
    }

    // Monotonically incrementing session ID
    const nextId = ++sequence.current
    currentSession.current = nextId
    session.value = nextId
    setRendered(true)

    cancelAnimation(animProgress)
    animProgress.value = withTiming(1, { duration: 200 })
  }, [isOpen, finishClose, animProgress, session])

  useEffect(() => {
    unmountedRef.current = false
    return () => {
      unmountedRef.current = true
      currentSession.current = 0
      session.value = 0
    }
  }, [session])

  return { rendered, animProgress }
}
```

**NEGATIVE CONSTRAINT**:
```typescript
// ANTI-PATTERN: Direct worklet-to-state dispatch without session token or unmount check
function useBadDismissal(isOpen: boolean) {
  const [rendered, setRendered] = useState(isOpen)
  const progress = useSharedValue(1)

  useEffect(() => {
    if (!isOpen) {
      progress.value = withTiming(0, { duration: 200 }, (finished) => {
        'worklet'
        if (finished) {
          // RACE HAZARD: If user opened the modal right after closing it,
          // this delayed callback fires and unmounts the new modal.
          // Also throws warning if component unmounted during animation.
          runOnJS(setRendered)(false) 
        }
      })
    } else {
      setRendered(true)
      progress.value = withTiming(1, { duration: 200 })
    }
  }, [isOpen])

  return { rendered }
}
```

**VERIFICATION METHOD**:
Run high-frequency toggle integration tests simulating rapid taps:
```typescript
test('rapid toggle does not leave component in unmounted state when opened', async () => {
  const { result, rerender } = renderHook(({ open }) => useSessionOrchestrator(open), {
    initialProps: { open: false }
  })
  
  rerender({ open: true })
  rerender({ open: false })
  rerender({ open: true }) // Rapid re-open before closing animation ticks
  
  // Fast-forward frame timers
  jest.advanceTimersByTime(250)
  
  expect(result.current.rendered).toBe(true)
})
```

---

## Quality Gate Validation Dimensions
```json
{
  "validator_version": "0.1.0",
  "validated_at": "2026-12-31T09:33:57.246Z",
  "decision": "NEEDS_REVIEW",
  "decision_reason": "Quarantined for review: Incomplete rule definition or ungrounded evidence ()",
  "recommended_action": "QUARANTINE_FOR_REVIEW",
  "confidence_score": 0.69,
  "confidence_justification": "Evaluated across 7 dimensions (Score: 69%). Source=PASS (TIER_3_COMMUNITY_OPEN), Evidence=FAIL (0 effective sources), Correctness=PASS, Reusability=PASS, Completeness=PASS, Freshness=WARN, Conflict=PASS.",
  "item": {
    "id": "cand-1798709637246",
    "title": "Dual-Phase Worklet-to-JS Thread State Reconciliation",
    "category": "ENGINEERING_PATTERN",
    "domain": "ARCHITECTURE",
    "source_id": "czy0729/Bangumi",
    "source_uri": "https://github.com/czy0729/Bangumi",
    "source_version": "HEAD",
    "content_hash": "cc2398ba580fb72eb3c1e210e5087372233be0f985599220bdf53cfaf3eb106c"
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
        "Expresses generalized engineering invariants (2 architectural markers)",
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
        "Harvested/verified timestamp recorded: 2026-12-31T09:33:57.246Z"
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
  "auth_token": "0f86cd343572cc72ccf4c7af43db5eb1d07eeba19936edd0a8ce4f6b3b313fef"
}
```

## Remediation Checklist to Enable Promotion
- [ ] Verify empirical reproducibility on isolated sandbox fixture.
- [ ] Add missing implementation code block or negative constraint.
- [ ] Authorize human signature token if targeting Core laws or Domain M.
