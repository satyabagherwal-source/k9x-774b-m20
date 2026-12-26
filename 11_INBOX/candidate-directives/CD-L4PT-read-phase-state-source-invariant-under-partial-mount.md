# Candidate Directive: [CD-L4PT] Read-Phase State Source Invariant Under Partial Mount

<!-- PROVENANCE_START
{
  "source_repository": "react-hook-form-react-hook-form-learnings",
  "source_url": "unknown",
  "source_version": "HEAD",
  "license": "Open-Source",
  "timestamp": "2026-12-26T10:44:16.075Z",
  "ai_provider": "universal-multi-artifact-distributor",
  "generator_version": "2.0.0-universal",
  "learning_id": "LEARN-EVO-react-hook-form-react-hook-form-learnings",
  "canonical_classification": "candidate_directive"
}
PROVENANCE_END -->
> **Provenance**: Harvested from [react-hook-form-react-hook-form-learnings](unknown) (Revision: `HEAD`).  
> **License**: Open-Source | **Timestamp**: `2026-12-26T10:44:16.075Z`  
> **Learning ID**: `LEARN-EVO-react-hook-form-react-hook-form-learnings`


## Lifecycle Status
- **Current Status**: `QUARANTINED_REJECT`
- **Rejection / Holding Reason**: Rejected fail-closed: MISSING_SOURCE_URI: Knowledge has no source URL or locator; NO_EVIDENCE_RECORDS: Knowledge item has zero associated evidence records
- **Retry Eligibility**: `YES`
- **Candidate Domain**: Domain D

## Original Learning Payload (100% Preserved)
**RULE**:
When computing composite collection values (e.g., Field Arrays) before all child inputs have mounted or after structural operations (e.g., form reset with `keepDefaultValues`), the retrieval logic MUST fall back to the live runtime value store (`_formValues`) if the requested path key exists, even if the global form mount flag (`_state.mount`) is false.

**WHY**:
Relying solely on a global boolean flag like `_state.mount` creates a state desynchronization window: during initialization, form resets, or fast state swaps, `_state.mount` is false (or not yet updated). If array helpers fall back exclusively to `_defaultValues`, newly supplied runtime values or reset values are ignored, resulting in empty render iterations or stale default value loops.

**WHEN TO APPLY**:
State-management libraries where data retrieval decisions branch on lifecycle state flags (mounted/unmounted) versus physical presence of data keys.

**VERIFIED IMPLEMENTATION PATTERN**:
```typescript
export function resolveFieldArrayValues<T>(
  name: string,
  state: { mount: boolean },
  formValues: Record<string, unknown>,
  defaultValues: Record<string, unknown>,
  shouldUnregister: boolean
): Partial<T>[] {
  // Check if form is mounted OR if the field key physically exists in runtime values
  const hasRuntimeData = Object.prototype.hasOwnProperty.call(formValues, name);
  const dataSource = (state.mount || hasRuntimeData) ? formValues : defaultValues;

  const fallback = shouldUnregister ? (defaultValues[name] ?? []) : [];
  const rawValues = dataSource[name] ?? fallback;

  return Array.isArray(rawValues) ? (rawValues.filter(Boolean) as Partial<T>[]) : [];
}
```

**NEGATIVE CONSTRAINT**:
```typescript
// ANTI-PATTERN: Gating runtime value access strictly behind the global mount flag
const values = _state.mount ? _formValues : _defaultValues;
// BUG: When resetting data before mount or inside keepDefaultValues transitions,
// _state.mount is false, completely ignoring fresh formValues already populated in memory!
```

**VERIFICATION METHOD**:
Instantiate a form with nested field arrays and `shouldUnregister: true`. Trigger a `reset(newValues, { keepDefaultValues: true })` and assert that the DOM reflects `newValues.length` rows rather than `defaultValues.length`.

---

## Quality Gate Validation Dimensions
```json
{
  "validator_version": "0.1.0",
  "validated_at": "2026-12-26T10:44:16.289Z",
  "decision": "REJECT",
  "decision_reason": "Rejected fail-closed: MISSING_SOURCE_URI: Knowledge has no source URL or locator; NO_EVIDENCE_RECORDS: Knowledge item has zero associated evidence records",
  "recommended_action": "REJECT_FAIL_CLOSED",
  "confidence_score": 0,
  "confidence_justification": "Evaluated across 7 dimensions (Score: 0%). Source=FAIL (UNTRUSTED_EXTERNAL), Evidence=WARN (0 effective sources), Correctness=PASS, Reusability=PASS, Completeness=PASS, Freshness=WARN, Conflict=PASS.",
  "item": {
    "id": "cand-1798281856289",
    "title": "Read-Phase State Source Invariant Under Partial Mount",
    "category": "ENGINEERING_PATTERN",
    "domain": "ARCHITECTURE",
    "source_id": "react-hook-form-react-hook-form-learnings",
    "source_uri": "",
    "source_version": "HEAD",
    "content_hash": "0e8a1c379e0173900e61916e4c8c8d289be4c07ac43f8a51d67b8c8878535bce"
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
        "Harvested/verified timestamp recorded: 2026-12-26T10:44:16.289Z"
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
  "auth_token": "726b8d34c7d81a30040558d8f69cd308a01359e303ee9ba770f0f6e88fd5f39d"
}
```

## Remediation Checklist to Enable Promotion
- [ ] Verify empirical reproducibility on isolated sandbox fixture.
- [ ] Add missing implementation code block or negative constraint.
- [ ] Authorize human signature token if targeting Core laws or Domain M.
