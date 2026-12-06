# Candidate Directive: [CD-8A5D] Referential Stability Preservation for Proxy-Observed Nested Maps

<!-- PROVENANCE_START
{
  "source_repository": "react-hook-form/react-hook-form",
  "source_url": "https://github.com/react-hook-form/react-hook-form",
  "source_version": "a85d86e5",
  "license": "MIT",
  "timestamp": "2026-12-06T09:04:53.089Z",
  "ai_provider": "google-gemini-cloud-agent",
  "generator_version": "2.0.0-universal",
  "learning_id": "learn-github-react-hook-form-react-hook-form",
  "canonical_classification": "candidate_directive"
}
PROVENANCE_END -->
> **Provenance**: Harvested from [react-hook-form/react-hook-form](https://github.com/react-hook-form/react-hook-form) (Revision: `a85d86e5`).  
> **License**: MIT | **Timestamp**: `2026-12-06T09:04:53.089Z`  
> **Learning ID**: `learn-github-react-hook-form-react-hook-form`


## Lifecycle Status
- **Current Status**: `STAGED_FOR_REVIEW`
- **Rejection / Holding Reason**: Quarantined for review: Incomplete rule definition or ungrounded evidence ()
- **Retry Eligibility**: `YES`
- **Candidate Domain**: Domain H

## Original Learning Payload (100% Preserved)
**RULE**:
When updating deeply nested sub-states (such as `formState.dirtyFields` or `formState.touchedFields`), mutation pipelines MUST NOT construct a new root container reference if the semantic contents of the tracking map have not changed after re-evaluating field values against defaults.

**WHY**:
Downstream React consumers often memoize hooks, selectors, or components based on shallow object equality: `useEffect(..., [formState.dirtyFields])` or `useMemo(..., [formState.dirtyFields])`. Rebuilding the `dirtyFields` dictionary on every programmatic `setValue` invocation creates a new object reference even when no field has flipped dirty state, causing downstream render cascading and breaking referential stability.

**WHEN TO APPLY**:
State managers tracking sets, maps, or nested paths (e.g., `dirtyFields`, `errors`, `touched`) that expose internal states via proxies or direct object access.

**VERIFIED IMPLEMENTATION PATTERN**:
```typescript
// Path: src/logic/setDirtyState.ts
export function updateDirtyFields<T extends Record<string, any>>(
  target: T,
  path: string,
  isDirty: boolean,
): boolean {
  const currentVal = get(target, path);
  const alreadyDirty = !!currentVal;

  // Invariant: If state is unchanged, return false to prevent reference regeneration
  if (alreadyDirty === isDirty) {
    return false; 
  }

  if (isDirty) {
    set(target, path, true);
  } else {
    unset(target, path);
  }

  return true; // Indicates mutation occurred; callers may now clone target
}

// In createFormControl:
const setDirty = (name: string, isDirty: boolean) => {
  const hasChanged = updateDirtyFields(_formState.dirtyFields, name, isDirty);
  if (hasChanged) {
    // Only construct a brand new object identity when keys actually flip
    _formState.dirtyFields = { ..._formState.dirtyFields };
    _subjects.state.next({ dirtyFields: _formState.dirtyFields });
  }
};
```

**NEGATIVE CONSTRAINT**:
```typescript
// ANTI-PATTERN: Rebuilding container indiscriminately on every update pass
const setDirty = (name: string, isDirty: boolean) => {
  // Always cloning destroys referential stability!
  const newDirtyFields = cloneDeep(_formState.dirtyFields);
  if (isDirty) {
    set(newDirtyFields, name, true);
  } else {
    unset(newDirtyFields, name);
  }
  // Even if the field was already dirty, reference is now changed!
  _formState.dirtyFields = newDirtyFields;
  _subjects.state.next({ dirtyFields: _formState.dirtyFields });
};
```

**VERIFICATION METHOD**:
```typescript
it('preserves referential stability of dirtyFields when field remains dirty', () => {
  const api = createFormControl({ defaultValues: { a: '' } });
  api.setValue('a', 'first-change', { shouldDirty: true });
  const ref1 = api.control._formState.dirtyFields;

  api.setValue('a', 'second-change', { shouldDirty: true });
  const ref2 = api.control._formState.dirtyFields;

  expect(ref1).toBe(ref2); // Must maintain exact object identity
});
```

---

## Quality Gate Validation Dimensions
```json
{
  "validator_version": "0.1.0",
  "validated_at": "2026-12-06T09:04:53.088Z",
  "decision": "NEEDS_REVIEW",
  "decision_reason": "Quarantined for review: Incomplete rule definition or ungrounded evidence ()",
  "recommended_action": "QUARANTINE_FOR_REVIEW",
  "confidence_score": 0.69,
  "confidence_justification": "Evaluated across 7 dimensions (Score: 69%). Source=PASS (TIER_3_COMMUNITY_OPEN), Evidence=FAIL (0 effective sources), Correctness=PASS, Reusability=PASS, Completeness=PASS, Freshness=WARN, Conflict=PASS.",
  "item": {
    "id": "cand-1796547893088",
    "title": "Referential Stability Preservation for Proxy-Observed Nested Maps",
    "category": "ENGINEERING_PATTERN",
    "domain": "ARCHITECTURE",
    "source_id": "react-hook-form/react-hook-form",
    "source_uri": "https://github.com/react-hook-form/react-hook-form",
    "source_version": "HEAD",
    "content_hash": "257b05750b94ce54119347a6c5c95532c73779a1182c705dc3b2891a3079344f"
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
        "Harvested/verified timestamp recorded: 2026-12-06T09:04:53.088Z"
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
  "auth_token": "0fd85d30112311740a78f05f70ee9ba3c11a0b760d2df58ac6447dc3a654777c"
}
```

## Remediation Checklist to Enable Promotion
- [ ] Verify empirical reproducibility on isolated sandbox fixture.
- [ ] Add missing implementation code block or negative constraint.
- [ ] Authorize human signature token if targeting Core laws or Domain M.
