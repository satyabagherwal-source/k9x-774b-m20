# Candidate Directive: [CD-8A5B] Focus Eligibility Invariant for Programmatic Form Traversals

<!-- PROVENANCE_START
{
  "source_repository": "react-hook-form/react-hook-form",
  "source_url": "https://github.com/react-hook-form/react-hook-form",
  "source_version": "a85d86e5",
  "license": "MIT",
  "timestamp": "2026-12-06T09:04:53.087Z",
  "ai_provider": "google-gemini-cloud-agent",
  "generator_version": "2.0.0-universal",
  "learning_id": "learn-github-react-hook-form-react-hook-form",
  "canonical_classification": "candidate_directive"
}
PROVENANCE_END -->
> **Provenance**: Harvested from [react-hook-form/react-hook-form](https://github.com/react-hook-form/react-hook-form) (Revision: `a85d86e5`).  
> **License**: MIT | **Timestamp**: `2026-12-06T09:04:53.087Z`  
> **Learning ID**: `learn-github-react-hook-form-react-hook-form`


## Lifecycle Status
- **Current Status**: `STAGED_FOR_REVIEW`
- **Rejection / Holding Reason**: Quarantined for review: Incomplete rule definition or ungrounded evidence ()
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
      }
    }
  }
  return false;
};
```

**NEGATIVE CONSTRAINT**:
```typescript
// ANTI-PATTERN: Direct invocation assuming existence of focus method implies focusability
const focusFirstError = (errors, fields) => {
  for (const name in fields) {
    if (errors[name] && fields[name]?.ref?.focus) {
      // FAILS: Hidden inputs have .focus() on HTMLInputElement prototype, 
      // but calling it produces no focus and halts the search loop!
      fields[name].ref.focus();
      return true;
    }
  }
};
```

**VERIFICATION METHOD**:
Verify using JSDOM / Testing Library tests where a hidden input appears first in schema order:
```typescript
it('skips hidden and disabled inputs when focusing the first invalid field', () => {
  const hiddenRef = { focus: jest.fn(), type: 'hidden', disabled: false };
  const disabledRef = { focus: jest.fn(), type: 'text', disabled: true };
  const validRef = { focus: jest.fn(), type: 'text', disabled: false };

  const fields = {
    fieldA: { ref: hiddenRef },
    fieldB: { ref: disabledRef },
    fieldC: { ref: validRef },
  };
  const errors = { fieldA: true, fieldB: true, fieldC: true };

  const focused = focusFirstError(errors, fields);
  expect(focused).toBe(true);
  expect(hiddenRef.focus).not.toHaveBeenCalled();
  expect(disabledRef.focus).not.toHaveBeenCalled();
  expect(validRef.focus).toHaveBeenCalledTimes(1);
});
```

---

## Quality Gate Validation Dimensions
```json
{
  "validator_version": "0.1.0",
  "validated_at": "2026-12-06T09:04:53.085Z",
  "decision": "NEEDS_REVIEW",
  "decision_reason": "Quarantined for review: Incomplete rule definition or ungrounded evidence ()",
  "recommended_action": "QUARANTINE_FOR_REVIEW",
  "confidence_score": 0.69,
  "confidence_justification": "Evaluated across 7 dimensions (Score: 69%). Source=PASS (TIER_3_COMMUNITY_OPEN), Evidence=FAIL (0 effective sources), Correctness=PASS, Reusability=PASS, Completeness=PASS, Freshness=WARN, Conflict=PASS.",
  "item": {
    "id": "cand-1796547893085",
    "title": "Focus Eligibility Invariant for Programmatic Form Traversals",
    "category": "ENGINEERING_PATTERN",
    "domain": "ARCHITECTURE",
    "source_id": "react-hook-form/react-hook-form",
    "source_uri": "https://github.com/react-hook-form/react-hook-form",
    "source_version": "HEAD",
    "content_hash": "f956412893f97a4228cc77721ee68b7f17c1905fe89782e0c08def40d034e56a"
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
        "Harvested/verified timestamp recorded: 2026-12-06T09:04:53.085Z"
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
  "auth_token": "5677c94ec9af52beb86b45433e5d3e55a979f89e8d1edc21855ee7ba00565f47"
}
```

## Remediation Checklist to Enable Promotion
- [ ] Verify empirical reproducibility on isolated sandbox fixture.
- [ ] Add missing implementation code block or negative constraint.
- [ ] Authorize human signature token if targeting Core laws or Domain M.
