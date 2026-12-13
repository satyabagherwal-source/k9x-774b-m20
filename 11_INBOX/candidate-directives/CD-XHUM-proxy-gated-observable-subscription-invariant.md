# Candidate Directive: [CD-XHUM] Proxy-Gated Observable Subscription Invariant

<!-- PROVENANCE_START
{
  "source_repository": "react-hook-form/react-hook-form",
  "source_url": "https://github.com/react-hook-form/react-hook-form",
  "source_version": "59443a89",
  "license": "MIT",
  "timestamp": "2026-12-13T08:26:11.998Z",
  "ai_provider": "google-gemini-cloud-agent",
  "generator_version": "2.0.0-universal",
  "learning_id": "learn-github-react-hook-form-react-hook-form",
  "canonical_classification": "candidate_directive"
}
PROVENANCE_END -->
> **Provenance**: Harvested from [react-hook-form/react-hook-form](https://github.com/react-hook-form/react-hook-form) (Revision: `59443a89`).  
> **License**: MIT | **Timestamp**: `2026-12-13T08:26:11.998Z`  
> **Learning ID**: `learn-github-react-hook-form-react-hook-form`


## Lifecycle Status
- **Current Status**: `STAGED_FOR_REVIEW`
- **Rejection / Holding Reason**: Quarantined for review: Incomplete rule definition or ungrounded evidence ()
- **Retry Eligibility**: `YES`
- **Candidate Domain**: Domain K

## Original Learning Payload (100% Preserved)
**RULE**:
When implementing high-frequency state management in UI runtime environments, the engine MUST NOT trigger component re-renders on state mutations unless the consuming component has explicitly evaluated the specific state property getter during its render phase.

**WHY**:
In monolithic form states containing dozens or hundreds of fields, dispatching global state notifications on every input keystroke causes $O(N)$ re-renders across all consumer components. By gating emissions through getter-intercepted subscription bitmasks or proxy maps (`_proxyFormState`), re-render frequency drops from $O(Keystrokes \times Fields)$ to $O(ObservedMutations)$, preventing input lag, frame drops, and garbage collection pressure.

**WHEN TO APPLY**:
Apply to any state management library, complex form architecture, or dashboard store where state updates occur at 60Hz/120Hz (keystrokes, mouse moves, web sockets) while UI components only render subsets of that state.

**VERIFIED IMPLEMENTATION PATTERN**:
```typescript
import { VALIDATION_MODE } from '../constants';
import type { Control, FieldValues, FormState, ReadFormState } from '../types';

/**
 * Wraps formState in getter traps to track property access during rendering.
 * Only properties read during render are marked as subscribed.
 */
export const getProxyFormState = <TFieldValues extends FieldValues>(
  formState: FormState<TFieldValues>,
  control: Control<TFieldValues>,
  localProxyFormState?: ReadFormState,
  isRoot = true,
): FormState<TFieldValues> => {
  const result = {} as FormState<TFieldValues>;

  for (const key in formState) {
    Object.defineProperty(result, key, {
      get: () => {
        const propKey = key as keyof FormState<TFieldValues> & keyof ReadFormState;

        // Mark internal tracking mask so updates to this key will notify this subscriber
        if (control._proxyFormState[propKey] !== VALIDATION_MODE.all) {
          control._proxyFormState[propKey] = !isRoot || VALIDATION_MODE.all;
        }

        if (localProxyFormState) {
          localProxyFormState[propKey] = true;
        }

        return formState[propKey];
      },
      enumerable: true,
      configurable: true,
    });
  }

  return result;
};

/**
 * Filter function to abort re-render if updated state keys are not subscribed.
 */
export const shouldRenderFormState = <T extends FieldValues, K extends ReadFormState>(
  formStateData: Partial<FormState<T>> & { name?: string },
  proxyFormState: K,
  isRoot?: boolean,
): boolean => {
  const keys = Object.keys(formStateData).filter((k) => k !== 'name');

  return (
    !keys.length ||
    (isRoot && keys.length >= Object.keys(proxyFormState).length) ||
    keys.some(
      (key) =>
        proxyFormState[key as keyof ReadFormState] === (!isRoot || VALIDATION_MODE.all),
    )
  );
};
```

**NEGATIVE CONSTRAINT**:
```typescript
// ANTI-PATTERN: Indiscriminately triggering component updates on any internal state change
export const useBadStore = (control) => {
  const [, forceUpdate] = useState({});
  useEffect(() => {
    // Subscribes to EVERY mutation: triggers re-render even if the component
    // only wanted `isSubmitting` and a keystroke changed `values.firstName`
    return control.subscribe(() => {
      forceUpdate({});
    });
  }, [control]);
};
```

**VERIFICATION METHOD**:
Verify using a Playwright / Jest assertion counter verifying that updating an unobserved field does not increment the component render counter:
```typescript
it('should not re-render component when untracked state changes', () => {
  let renderCount = 0;
  const Component = () => {
    const { register, formState: { isSubmitting } } = useForm();
    renderCount++;
    return <input {...register('firstName')} />;
  };
  const { getByRole } = render(<Component />);
  expect(renderCount).toBe(1);
  fireEvent.change(getByRole('textbox'), { target: { value: 'Jane' } });
  expect(renderCount).toBe(1); // Invariant maintained: no re-render because `isDirty`/`values` not read
});
```

---

## Quality Gate Validation Dimensions
```json
{
  "validator_version": "0.1.0",
  "validated_at": "2026-12-13T08:26:11.996Z",
  "decision": "NEEDS_REVIEW",
  "decision_reason": "Quarantined for review: Incomplete rule definition or ungrounded evidence ()",
  "recommended_action": "QUARANTINE_FOR_REVIEW",
  "confidence_score": 0.69,
  "confidence_justification": "Evaluated across 7 dimensions (Score: 69%). Source=PASS (TIER_3_COMMUNITY_OPEN), Evidence=FAIL (0 effective sources), Correctness=PASS, Reusability=PASS, Completeness=PASS, Freshness=WARN, Conflict=PASS.",
  "item": {
    "id": "cand-1797150371996",
    "title": "Proxy-Gated Observable Subscription Invariant",
    "category": "ENGINEERING_PATTERN",
    "domain": "ARCHITECTURE",
    "source_id": "react-hook-form/react-hook-form",
    "source_uri": "https://github.com/react-hook-form/react-hook-form",
    "source_version": "HEAD",
    "content_hash": "9f7cabe943e269d16f2c48676cb3ba0457402eeeb67f589d0f1969354a76941b"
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
        "Expresses generalized engineering invariants (3 architectural markers)",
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
        "Harvested/verified timestamp recorded: 2026-12-13T08:26:11.996Z"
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
  "auth_token": "ce060636e76598f054ed9751344c8f7a3dbd5c0c90b76db6239abc8837b36ac8"
}
```

## Remediation Checklist to Enable Promotion
- [ ] Verify empirical reproducibility on isolated sandbox fixture.
- [ ] Add missing implementation code block or negative constraint.
- [ ] Authorize human signature token if targeting Core laws or Domain M.
