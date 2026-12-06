# Candidate Directive: [CD-AHJI] Focus Eligibility Invariant for Programmatic Form Traversals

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
- **Candidate Domain**: Domain K

## Original Learning Payload (100% Preserved)
**RULE**:
Before invoking programmatic `.focus()` on a registered element reference during error handling, field array mutations, or focus restoration workflows, the system MUST verify that the element reference is an active, visible, non-disabled DOM node possessing a valid `.focus` method, MUST NOT have `type === 'hidden'`, and MUST NOT have `disabled === true`.

**WHY**:
Attempting to trigger `.focus()` on an `<input type="hidden">` or `<input disabled>` causes silent execution failures or no-ops, but more critically, when an engine searches a list of invalid fields to place user focus on the first error, selecting a hidden or disabled element halts the iteration prematurely (e.g., returning early because a field was encountered), leaving the user stranded without interactive focus or screen reader notification.

**WHEN TO APPLY**:
Form engines, modal focus traps, accessibility (a11y) focus management layers, and step-wizard navigations interacting with native or custom input refs.

**VERIFIED IMPLEMENTATION PATTERN**:
```typescript
// Path: src/utils/isFocusable.ts
import type { Ref } from '../types';

export interface FocusableElement {
  focus: (options?: FocusOptions) => void;
  disabled?: boolean;
  type?: string;
}

/**
 * Type guard asserting element can receive interactive DOM focus.
 * Blocks hidden inputs, disabled inputs, and malformed ref targets.
 */
export const isFocusable = (ref: unknown): ref is FocusableElement => {
  if (!ref || typeof ref !== 'object') {
    return false;
  }
  
  const element = ref as Partial<FocusableElement>;
  
  return (
    typeof element.focus === 'function' &&
    !element.disabled &&
    element.type !== 'hidden'
  );
};

// Consumption in traversal loop:
export const focusFirstError = (
  errors: Record<string, unknown>,
  fields: Record<string, { ref: unknown }>,
): boolean => {
  for (const name in fields) {
    if (errors[name]) {
      const fieldRef = fields[name]?.ref;
      if (isFocusable(fieldRef)) {
        fieldRef.focus();
        return true; // Successfully transferred focus

## Quality Gate Validation Dimensions
```json
{
  "validator_version": "0.1.0",
  "validated_at": "2026-12-06T09:06:35.981Z",
  "decision": "REJECT",
  "decision_reason": "Rejected fail-closed: MISSING_SOURCE_URI: Knowledge has no source URL or locator; NO_EVIDENCE_RECORDS: Knowledge item has zero associated evidence records",
  "recommended_action": "REJECT_FAIL_CLOSED",
  "confidence_score": 0,
  "confidence_justification": "Evaluated across 7 dimensions (Score: 0%). Source=FAIL (UNTRUSTED_EXTERNAL), Evidence=WARN (0 effective sources), Correctness=PASS, Reusability=PASS, Completeness=PASS, Freshness=WARN, Conflict=PASS.",
  "item": {
    "id": "cand-1796547995981",
    "title": "Focus Eligibility Invariant for Programmatic Form Traversals",
    "category": "ENGINEERING_PATTERN",
    "domain": "ARCHITECTURE",
    "source_id": "react-hook-form-react-hook-form-learnings",
    "source_uri": "",
    "source_version": "HEAD",
    "content_hash": "5544707cfeb84eb4ce610717e169ff4a2f8847e5c468d86648f0ff9491b0dac3"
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
        "Harvested/verified timestamp recorded: 2026-12-06T09:06:35.981Z"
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
  "auth_token": "9aa0af1ddf4b010fd49ace749dfd8bc86643b024b54afbc7e60288120f56b3ed"
}
```

## Remediation Checklist to Enable Promotion
- [ ] Verify empirical reproducibility on isolated sandbox fixture.
- [ ] Add missing implementation code block or negative constraint.
- [ ] Authorize human signature token if targeting Core laws or Domain M.
