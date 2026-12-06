# Candidate Directive: [CD-AHJI] Referential Stability Preservation for Proxy-Observed Nested Maps

<!-- PROVENANCE_START
{
  "source_repository": "react-hook-form-react-hook-form-learnings",
  "source_url": "unknown",
  "source_version": "HEAD",
  "license": "Open-Source",
  "timestamp": "2026-12-06T09:06:35.813Z",
  "ai_provider": "universal-multi-artifact-distributor",
  "generator_version": "2.0.0-universal",
  "learning_id": "LEARN-EVO-react-hook-form-react-hook-form-learnings",
  "canonical_classification": "candidate_directive"
}
PROVENANCE_END -->
> **Provenance**: Harvested from [react-hook-form-react-hook-form-learnings](unknown) (Revision: `HEAD`).  
> **License**: Open-Source | **Timestamp**: `2026-12-06T09:06:35.813Z`  
> **Learning ID**: `LEARN-EVO-react-hook-form-react-hook-form-learnings`


## Lifecycle Status
- **Current Status**: `QUARANTINED_REJECT`
- **Rejection / Holding Reason**: Rejected fail-closed: MISSING_SOURCE_URI: Knowledge has no source URL or locator; NO_EVIDENCE_RECORDS: Knowledge item has zero associated evidence records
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

## Quality Gate Validation Dimensions
```json
{
  "validator_version": "0.1.0",
  "validated_at": "2026-12-06T09:06:35.982Z",
  "decision": "REJECT",
  "decision_reason": "Rejected fail-closed: MISSING_SOURCE_URI: Knowledge has no source URL or locator; NO_EVIDENCE_RECORDS: Knowledge item has zero associated evidence records",
  "recommended_action": "REJECT_FAIL_CLOSED",
  "confidence_score": 0,
  "confidence_justification": "Evaluated across 7 dimensions (Score: 0%). Source=FAIL (UNTRUSTED_EXTERNAL), Evidence=WARN (0 effective sources), Correctness=PASS, Reusability=PASS, Completeness=PASS, Freshness=WARN, Conflict=PASS.",
  "item": {
    "id": "cand-1796547995982",
    "title": "Referential Stability Preservation for Proxy-Observed Nested Maps",
    "category": "ENGINEERING_PATTERN",
    "domain": "ARCHITECTURE",
    "source_id": "react-hook-form-react-hook-form-learnings",
    "source_uri": "",
    "source_version": "HEAD",
    "content_hash": "f6832d6b2867136fc59069592487e9f1c475e536cac5cb7faa73e05f07a915c6"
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
        "Harvested/verified timestamp recorded: 2026-12-06T09:06:35.982Z"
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
  "auth_token": "d9961640db2b938042424536c00f1b5d080aae17c7bed9a663fc9cc50efd75b5"
}
```

## Remediation Checklist to Enable Promotion
- [ ] Verify empirical reproducibility on isolated sandbox fixture.
- [ ] Add missing implementation code block or negative constraint.
- [ ] Authorize human signature token if targeting Core laws or Domain M.
