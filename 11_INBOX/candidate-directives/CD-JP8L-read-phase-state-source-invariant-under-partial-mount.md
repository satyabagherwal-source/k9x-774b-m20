# Candidate Directive: [CD-JP8L] Read-Phase State Source Invariant Under Partial Mount

<!-- PROVENANCE_START
{
  "source_repository": "react-hook-form/react-hook-form",
  "source_url": "https://github.com/react-hook-form/react-hook-form",
  "source_version": "6b1712d6",
  "license": "MIT",
  "timestamp": "2026-12-26T10:43:09.573Z",
  "ai_provider": "google-gemini-cloud-agent",
  "generator_version": "2.0.0-universal",
  "learning_id": "learn-github-react-hook-form-react-hook-form",
  "canonical_classification": "candidate_directive"
}
PROVENANCE_END -->
> **Provenance**: Harvested from [react-hook-form/react-hook-form](https://github.com/react-hook-form/react-hook-form) (Revision: `6b1712d6`).  
> **License**: MIT | **Timestamp**: `2026-12-26T10:43:09.573Z`  
> **Learning ID**: `learn-github-react-hook-form-react-hook-form`


## Lifecycle Status
- **Current Status**: `STAGED_FOR_REVIEW`
- **Rejection / Holding Reason**: Quarantined for review: Incomplete rule definition or ungrounded evidence ()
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
  "validated_at": "2026-12-26T10:43:09.572Z",
  "decision": "NEEDS_REVIEW",
  "decision_reason": "Quarantined for review: Incomplete rule definition or ungrounded evidence ()",
  "recommended_action": "QUARANTINE_FOR_REVIEW",
  "confidence_score": 0.69,
  "confidence_justification": "Evaluated across 7 dimensions (Score: 69%). Source=PASS (TIER_3_COMMUNITY_OPEN), Evidence=FAIL (0 effective sources), Correctness=PASS, Reusability=PASS, Completeness=PASS, Freshness=WARN, Conflict=PASS.",
  "item": {
    "id": "cand-1798281789572",
    "title": "Read-Phase State Source Invariant Under Partial Mount",
    "category": "ENGINEERING_PATTERN",
    "domain": "ARCHITECTURE",
    "source_id": "react-hook-form/react-hook-form",
    "source_uri": "https://github.com/react-hook-form/react-hook-form",
    "source_version": "HEAD",
    "content_hash": "0e8a1c379e0173900e61916e4c8c8d289be4c07ac43f8a51d67b8c8878535bce"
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
        "Harvested/verified timestamp recorded: 2026-12-26T10:43:09.572Z"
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
  "auth_token": "73dac071093d3f678dbc5e5b4168826b7fd1fcbd127f029f40d5002386c4ef82"
}
```

## Remediation Checklist to Enable Promotion
- [ ] Verify empirical reproducibility on isolated sandbox fixture.
- [ ] Add missing implementation code block or negative constraint.
- [ ] Authorize human signature token if targeting Core laws or Domain M.
