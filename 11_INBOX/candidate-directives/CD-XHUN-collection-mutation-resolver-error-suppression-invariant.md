# Candidate Directive: [CD-XHUN] Collection Mutation Resolver Error Suppression Invariant

<!-- PROVENANCE_START
{
  "source_repository": "react-hook-form/react-hook-form",
  "source_url": "https://github.com/react-hook-form/react-hook-form",
  "source_version": "59443a89",
  "license": "MIT",
  "timestamp": "2026-12-13T08:26:11.999Z",
  "ai_provider": "google-gemini-cloud-agent",
  "generator_version": "2.0.0-universal",
  "learning_id": "learn-github-react-hook-form-react-hook-form",
  "canonical_classification": "candidate_directive"
}
PROVENANCE_END -->
> **Provenance**: Harvested from [react-hook-form/react-hook-form](https://github.com/react-hook-form/react-hook-form) (Revision: `59443a89`).  
> **License**: MIT | **Timestamp**: `2026-12-13T08:26:11.999Z`  
> **Learning ID**: `learn-github-react-hook-form-react-hook-form`


## Lifecycle Status
- **Current Status**: `STAGED_FOR_REVIEW`
- **Rejection / Holding Reason**: Quarantined for review: Incomplete rule definition or ungrounded evidence ()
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
// ANTI-PATTERN: Blindly assigning full resolver error tree to formState on collection append
const onAppend = (newItem) => {
  const nextValues = [...values, newItem];
  const { errors } = resolver(nextValues);
  // Directly writing schema output causes newly appended item 
  // to display red required error states before the user even focuses the inputs!
  setErrors(errors);
};
```

**VERIFICATION METHOD**:
Automated integration test asserting that appending an empty item triggers collection-level checks (e.g., maximum array length exceeded) but leaves individual row errors unrendered:
```typescript
it('suppresses new row errors but keeps root collection error on append', async () => {
  render(<ArrayForm maxLength={2} defaultValues={{ list: [{ val: 'A' }, { val: 'B' }] }} />);
  fireEvent.click(screen.getByRole('button', { name: 'append' })); // exceeds max 2
  
  await waitFor(() => {
    expect(screen.getByText('Too many items')).toBeInTheDocument(); // Root collection error
  });
  expect(screen.queryByText('Row value is required')).not.toBeInTheDocument(); // Untouched row error suppressed
});
```

---

## Quality Gate Validation Dimensions
```json
{
  "validator_version": "0.1.0",
  "validated_at": "2026-12-13T08:26:11.998Z",
  "decision": "NEEDS_REVIEW",
  "decision_reason": "Quarantined for review: Incomplete rule definition or ungrounded evidence ()",
  "recommended_action": "QUARANTINE_FOR_REVIEW",
  "confidence_score": 0.69,
  "confidence_justification": "Evaluated across 7 dimensions (Score: 69%). Source=PASS (TIER_3_COMMUNITY_OPEN), Evidence=FAIL (0 effective sources), Correctness=PASS, Reusability=PASS, Completeness=PASS, Freshness=WARN, Conflict=PASS.",
  "item": {
    "id": "cand-1797150371998",
    "title": "Collection Mutation Resolver Error Suppression Invariant",
    "category": "ENGINEERING_PATTERN",
    "domain": "ARCHITECTURE",
    "source_id": "react-hook-form/react-hook-form",
    "source_uri": "https://github.com/react-hook-form/react-hook-form",
    "source_version": "HEAD",
    "content_hash": "166e61b033a06b3523f421b4dad132acfe1b44bc8584d5aac6c94768563cc779"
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
        "Harvested/verified timestamp recorded: 2026-12-13T08:26:11.998Z"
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
  "auth_token": "2f639a8b86ecb835c97cbdbd2e93992e354b1cd90df524a1908906de8f91d4b0"
}
```

## Remediation Checklist to Enable Promotion
- [ ] Verify empirical reproducibility on isolated sandbox fixture.
- [ ] Add missing implementation code block or negative constraint.
- [ ] Authorize human signature token if targeting Core laws or Domain M.
