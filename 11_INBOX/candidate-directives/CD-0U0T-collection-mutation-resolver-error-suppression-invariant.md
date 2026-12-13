# Candidate Directive: [CD-0U0T] Collection Mutation Resolver Error Suppression Invariant

<!-- PROVENANCE_START
{
  "source_repository": "react-hook-form-react-hook-form-learnings",
  "source_url": "unknown",
  "source_version": "HEAD",
  "license": "Open-Source",
  "timestamp": "2026-12-13T08:28:43.105Z",
  "ai_provider": "universal-multi-artifact-distributor",
  "generator_version": "2.0.0-universal",
  "learning_id": "LEARN-EVO-react-hook-form-react-hook-form-learnings",
  "canonical_classification": "candidate_directive"
}
PROVENANCE_END -->
> **Provenance**: Harvested from [react-hook-form-react-hook-form-learnings](unknown) (Revision: `HEAD`).  
> **License**: Open-Source | **Timestamp**: `2026-12-13T08:28:43.105Z`  
> **Learning ID**: `LEARN-EVO-react-hook-form-react-hook-form-learnings`


## Lifecycle Status
- **Current Status**: `QUARANTINED_REJECT`
- **Rejection / Holding Reason**: Rejected fail-closed: MISSING_SOURCE_URI: Knowledge has no source URL or locator; NO_EVIDENCE_RECORDS: Knowledge item has zero associated evidence records
- **Retry Eligibility**: `YES`
- **Candidate Domain**: Domain K

## Original Learning Payload (100% Preserved)
**RULE**:
When programmatic collection modifications (such as appending, prepending, or inserting empty items into a dynamic list) trigger an external schema validation pass, the validation pipeline MUST strip row-level validation errors for newly created, untouched elements while MUST preserving root/collection-level constraint errors (e.g., minimum/maximum items) and pre-existing row errors.

**WHY**:
External schema validators (e.g., Zod, Yup) validate the entire object tree on mutation. When a user clicks "Add Item", validating the whole array reports that the brand-new row violates required-field constraints. Displaying validation errors on untouched form fields violates fundamental UX principles and causes premature user distress. The validation layer must distinguish between whole-array level errors (`items.root`) and indexed children (`items.0.name`), selectively pruning errors for rows that have not yet undergone user interaction.

**WHEN TO APPLY**:
Dynamic array manipulations, table editors, sub-document insertion workflows, and multi-entity forms backed by global schema validators with validation modes set to `onChange` or `all`.

**VERIFIED IMPLEMENTATION PATTERN**:
```typescript
import { cloneObject, deepEqual, get } from '../utils';
import type { FieldError, InternalFieldName } from '../types';

/**
 * Normalizes and filters resolver validation errors post array mutation.
 * Strips errors on untouched newly created array rows while preserving collection-level errors.
 */
export function filterUntouchedArrayErrors(
  resultErrors: Record<string, unknown>,
  existingErrors: Record<string, unknown> | undefined,
  arrayName: InternalFieldName,
): FieldError | undefined {
  const rawArrayErrors = get(resultErrors, arrayName) as Record<string, unknown> | undefined;
  if (!rawArrayErrors) {
    return undefined;
  }

  const existingArrayErrors = get(existingErrors, arrayName) as Record<string, unknown> | undefined;
  const filteredArrayErrors = cloneObject(rawArrayErrors);

  // Strip errors for row indices that did not exist or had no error prior to mutation
  for (const key of Object.keys(filteredArrayErrors)) {
    const isRowIndex = !Number.isNaN(+key);
    const hadPriorError = existingArrayErrors && Boolean(existingArrayErrors[key]);

    if (isRowIndex && !hadPriorError) {
      delete filteredArrayErrors[key];
    }
  }

  return Object.keys(filteredArrayErrors).length > 0
    ? (filteredArrayErrors as FieldError)
    : undefined;
}
```

**NEGATIVE CONSTRAINT**:
```typescript

## Quality Gate Validation Dimensions
```json
{
  "validator_version": "0.1.0",
  "validated_at": "2026-12-13T08:28:47.740Z",
  "decision": "REJECT",
  "decision_reason": "Rejected fail-closed: MISSING_SOURCE_URI: Knowledge has no source URL or locator; NO_EVIDENCE_RECORDS: Knowledge item has zero associated evidence records",
  "recommended_action": "REJECT_FAIL_CLOSED",
  "confidence_score": 0,
  "confidence_justification": "Evaluated across 7 dimensions (Score: 0%). Source=FAIL (UNTRUSTED_EXTERNAL), Evidence=WARN (0 effective sources), Correctness=PASS, Reusability=PASS, Completeness=PASS, Freshness=WARN, Conflict=PASS.",
  "item": {
    "id": "cand-1797150527740",
    "title": "Collection Mutation Resolver Error Suppression Invariant",
    "category": "ENGINEERING_PATTERN",
    "domain": "ARCHITECTURE",
    "source_id": "react-hook-form-react-hook-form-learnings",
    "source_uri": "",
    "source_version": "HEAD",
    "content_hash": "865c3943919361a8fe6a04ef5891bcbc9e96f9c8eb13284aca7ce9767d6d8202"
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
        "Harvested/verified timestamp recorded: 2026-12-13T08:28:47.740Z"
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
  "auth_token": "78a84946cd958d7a6adb34b6992f442f8a4db83035ccfbccbb96f52720f37ae5"
}
```

## Remediation Checklist to Enable Promotion
- [ ] Verify empirical reproducibility on isolated sandbox fixture.
- [ ] Add missing implementation code block or negative constraint.
- [ ] Authorize human signature token if targeting Core laws or Domain M.
